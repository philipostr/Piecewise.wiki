# Result
**Previous (dynamic string):** `$>number - 1`
- New syntax for users to learn
- More complex parsing
- Requires changes to language specs for good syntax highlighting
- Harder to maintain
- Hard to add more features/runes
- More rigid to use

**New (regular JS):** `$.set_number($.number - 1)`
- More familiar API syntax
- No extra parsing
- Vanilla JS, so no changes to language specs are required
- Less to maintain
- Functions are recognizable and easier to add new ones
- Provides a good precedent for future features (like subscribing to server events, rather than just state bindings)
- Safer from wrong usage or code injections

## Changes that need to be made
- [x] Remove `load`'s local `unload` array, use only `slf.unload`
- [x] Change states from arrays of functions into objects with methods
- [x] Build a state function object with all 3 state methods for all in-scope states
- [x] Burn the dynamic string system to the ground!
- [x] Move all state inits to isolated `state` functions (gets all INHERITED states' `snapshot` through destructuring parameters)
- [x] Move all callback data to isolated `callback` functions (gets all states' snapshots and setters through destructuring parameters)
- [x] Move all binding data to isolated `bind` functions (gets all states' snapshots through destructuring parameters)
- [ ] Change custom type inputs into states so that they could be binded and subscribed to
- [ ] Leave room for extra functions (pieces can implement a new optional `Piece` trait method)

# Derivation 
*(Original, look at what changes must be made to understand the final idea)*

Let's take the result JS load function of a regular button piece. It has been cleaned up to be easier to read, and does not include unnecessary parts for a button (e.g. unload).

```js
function load_Button$0(parent, inputs) {
    let slf = {
        element: document.createElement("button"),
        states: Object.create(parent.states),
        events: Object.create(parent.events),
    };
    {
        let sub_id = gen_sub_id();
        slf.element.id = "Button$0$" + sub_id;
        slf.element.className = "_p_Button";
        parent.element.appendChild(slf.element);
    }

    // Data initializations
    slf.element.innerHTML = "decrement";
    slf.element.onclick = () => {
        State.mutate(slf.states.number, (number) =>
            number - 1
        );
    }

    return () => {};
}
```

If we instead initialize `slf` inside a scope, we protect it from incorrect use by user-defined code. However, we also need to provide ways to interact with it in whatever the correct ways are (encapsulation), which can also generally wrap some more complex syntax into a neat easy-to-use package. To do this, we turn the `slf` definition scope into an anonymous function, define the interaction functions within it so that they can see `slf`, and return these functions from the outer function.

```js
function load_Button$0(parent, inputs) {
    const [mutate_state, set_property] = (() => {
        let slf = {
            element: document.createElement("button"),
            states: Object.create(parent.states),
            events: Object.create(parent.events),
        };

        let sub_id = gen_sub_id();
        slf.element.id = "Button$0$" + sub_id;
        slf.element.className = "_p_Button";
        parent.element.appendChild(slf.element);

        const mutate_state = (state, callback) => {
            State.mutate(slf.states[state], callback);
        };

        const set_property = (prop, value) => {
            slf.element[prop] = value;
        };

        return mutate_state, set_property;
    })();

    // Data initializations
    set_property("innerHTML", "decrement");
    set_property("onclick", () => {
        mutate_state("number", (x) => x - 1);
    });

    return () => {};
}
```

Let's keep track of what the user-defined code in the above snippet is. It is the number state mutation, which has previously been done through dynamic strings. In this case, the dynamic string would have been `$>number - 1`. Dynamic strings were useful so that the user did not need all the `State.mutate(slf.states.number, <actual mutation logic>)` boilerplate, which can get tedious and requires knowledge of internal processes like `State.mutate` as well as `slf` and its shape. With the snippet above, we can already get rid of dynamic strings, without requiring much boilerplate: `mutate_state("number", (x) => x - 1)`. Knowledge of the `mutate_state` function is required, but it's much less work and can be thought of as a simple API.

Lets go one step further. We are stopping user-defined code from messing with `slf` incorrectly, but what about `parent` (which is also another `slf`) and `inputs`? These are function parameters, so we can't as easily hide them from scope. So instead, we can quarantine the user-defined code into a separate function altogether, and call it from the load function, giving it only the data it would ever require (only the `slf` interaction functions and `inputs`). In fact, because we're quarantining user-defined code into a separate function, we can take `slf` out of its hidden scope in the load function, since nothing there will be messing with it anymore.

Furthermore, we can freeze the `inputs` object so that it doesn't get modified by user code. This is safe because `inputs` is only ever created, passed to a load function, and instantly dropped by its limited scope, so nothing else will be using it and therefore be in danger of possessing an object with unknowingly mutated behaviour.

```js
function load_Button$0(parent, inputs) {
    let slf = {
        element: document.createElement("button"),
        states: Object.create(parent.states),
        events: Object.create(parent.events),
    };

    let sub_id = gen_sub_id();
    slf.element.id = "Button$0$" + sub_id;
    slf.element.className = "_p_Button";
    parent.element.appendChild(slf.element);

    const mutate_state = (state, callback) => {
        State.mutate(slf.states[state], callback);
    };

    const set_property = (prop, value) => {
        slf.element[prop] = value;
    };
    
    logic_Button$0(Object.freeze(inputs), mutate_state, set_property);

    return () => {};
}

function logic_Button$0(inputs, mutate_state, set_property) {
    // Data initializations
    set_property("innerHTML", "decrement");
    set_property("onclick", () => {
        mutate_state("number", (x) => x - 1);
    });
}
```