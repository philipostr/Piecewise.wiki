# Static site generation

## Concept 5 - Pieces as first-class objects

_TODO_

---



## Concept 4 - Custom piece types

There needs to be a way to have reusable piece types, similarly to how `Button` and `Layout` exist and can be used with different data (and children if a container) in order to make unique pieces. In the case of custom types, the designer would be able to define a template using primitive types or even other custom types, with "missing" data that would be filled in on a use-by-use basis.

I was also hoping for chances to, as much as possible, not increase the size of the main Wisdom config file too much. This is a very good moment to do so; definitions of custom piece types could be in their own files, or potentially grouped together in other files. The latter is potentially better, but I will do the former for now because it's simpler.

<details>
<summary>Goal YAMLs</summary>

**Main config**
```yaml
data:
pieces:
  - Custom: 
      id: first
      type: CustomPiece
      inputs:
        initialValue: |
          5
        minimum: |
          1
        maximum: |
          10
  - Custom: 
      id: first
      type: CustomPiece
      inputs:
        initialValue: |
          15
        minimum: |
          11
        maximum: |
          20
```

**`CustomPiece` definition**
```yaml
inputs:
  initialValue:
    type: bind
    required: true
  minimum:
    type: bind
  maximum:
    type: bind

base:
  Layout:
    states:
      - int:
          id: number
          data:
            initialValue: |
              inputs.initialValue
            minimum: |
              inputs.minimum
            maximum: |
              inputs.maximum
    data:
      place-x: space-evenly
    pieces:
      - Button:
          data:
            text: |
              "decrement"
            onclick: |
              $>number - 1
      - Text:
          data:
            text: |
              $<number
      - Button:
          data:
            text: |
              "increment"
            onclick: |
              $>number + 1
```

</details>

### Results
In [bf6ca04](https://github.com/philipostr/Piecewise/commit/bf6ca0416fb95190e96f69edb21e09dfa59051c1), there were quite a few unexpected changes that were needed to have a clean and functional implementation:

1. I abolished state types. My initial reasoning for having it was that different types can have different data, for example integers could have a minimum and maximum value, strings could have a minimum and maximum length or only be within a pre-selected list of options, etc. However, I did have in mind that I wanted to support a `validate` callback that would let the user define anything that isn't possible with prebuilt data. So... why not just have the `validate` callback, and nothing else? I think it really simplifies things.

1. I added optional parameters for callback data. This makes it possible to support the state `validate` callback, where the callback will receive the new state value as input. I also allowed custom piece types to define parameters for their callback inputs, which makes them much more configurable and flexible.

1. Pieces now entirely create themselves by mutating `parent.element`, rather than the parent doing it. This allowed for things like pieces also generating their own sub-ids, which was impossible before since a sub-id was required to be equivalent between the piece's `id` in the DOM (set by the parent), and the `id` that was queried by the piece itself. All pieces now have completely random sub-ids between each other now, instead of it being something inherited.

1. I removed the `bind` and `callback` headers for dynamic string contexts. Because why have them? It's just unnecessary fluff, considering things are already set to be one or the other anyway, so the extra bit of validation doesn't really do anything. It only made sense when things could have been one or the other, but that's in the past.

The implementation itself is not actually that complex aside from the multitude of changes shown above. The idea was that `wisdom` would read every YAML file under `dist/custom_piece_types/`, deserialize them into structs that define the type's base piece and inputs if any, and store them in a global registry that would be queried when the main game config would specify a custom type.

A custom piece type is different from other pieces in that it is a piece in name only. No load functions are ever generated for the custom type itself, but rather its base piece. It is "transparent". The difference truly comes from how the base piece's load function gets _called_; an anonymous code block is built around the call site, to create an `inputs` object that will be passed to it. This is done so that input objects for different base piece loads, if multiple occur within the same parent, don't interfere with each other.

<details>
<summary>Result YAMLs</summary>

**Main config**
```yaml
data:
pieces:
  - Custom: 
      id: first
      type: CustomPiece
      inputs:
        initialValue: |
          5
        validate: |
          return newState >= 1 && newState <= 10
  - Custom: 
      id: first
      type: CustomPiece
      inputs:
        initialValue: |
          15
        validate: |
          return newState >= 11 && newState <= 20

```

**`CustomPiece` definition**
```yaml
inputs:
  - bind:
      id: initialValue
      required: true
  - callback:
      id: validate
      params: [newState]

base:
  Layout:
    id: MyLayout
    states:
      - id: number
        data:
          initialValue: |
            inputs.initialValue
          validate: |
            return inputs.validate(newState);
    data:
      placeX: space-evenly
    pieces:
      - Button:
          id: 0
          data:
            text: |
              "decrement"
            onclick: |
              $>number - 1
      - Text:
          id: thing
          data:
            text: |
              $<number
      - Button:
          id: 1
          data:
            text: |
              "increment"
            onclick: |
              $>number + 1

```

</details>

---



## Concept 3 - Dynamic piece generation

What if we want a dynamic amount of pieces depending on an integer state? We require some loop mechanism that generates pieces at runtime, dynamically, and is expressive enough to treat each piece as a separate object.

This needs 4 things:
1. The generated pieces can't all have the same ID, as that is not allowed in HTML
1. Updating the "generator" state should cause the loop to regenerate itself (ideally efficiently)
1. The generated pieces should be generalizable (i.e. a single piece config that gets used several times with potentially different values)
1. The generated pieces should be a part of the loop's parent, whether or not the loop is implemented as a piece

Furthermore, to visualize dynamic generation, I will also be implementing a `Layout` container piece (was mentioned in the previous PoC as `Grid`, is basically just a flexbox).

<details>
<summary>Goal YAML</summary>

```yaml
states:
  - int:
      id: number
      initialValue: 1
      maximum: 10
data:
pieces:
  - Button:
      id: 1
      data:
        text: |
          bind
          "Another one!"
        onclick: |
          callback
          $>number + 1
  - Layout:
      id: 1
      data:
        place-x: space-evenly
      pieces:
        - Generator:
            id: 1
            data:
              iterator: i
              object: |
                bind
                [...Array($<number)]
              type: index
            pieces:
              - Button:
                  id: 2
                  data:
                    text: |
                      bind
                      i
                    onclick: |
                      callback
                      alert("Clicked on " + i);
```

</details>

### Results

In [`fef4e4d`](https://github.com/philipostr/Piecewise/commit/fef4e4d708067166404bceb47435bec2a2e049de), dynamic piece generation was successfully PoC'd with the use of a new `Generator` piece. It is different from other container pieces, because it can only contain a single child piece called a "base". Let's go through the success criteria:

- [x] **Generated pieces can't have the same ID.** I realized that this must be true for all subtrees of a generated piece, since each of the sibling generated pieces would have similar subtrees. If I only give a unique ID to the direct generated piece but not to its subtree, things would still break. So now, all pieces are given sub-ids that they inherit from their parent, unless a new sub-id is created by the parent, which is just `Generator` (at least for now). 

  The piece load functions are still given the same `<Piece>$<ID>` name, but now they have an extra parameter that defines its sub-id which it must use to identify the HTML element (which are now `<Piece>$<ID>$<Sub-ID>`). This allows us to use the same load function for sibling generated pieces, and still distinguish between their respective elements in the document.

- [x] **Updating a `Generator` triggers a regeneration.** Because this is a PoC, I just made it reload the entire `Generator` from scratch, meaning that all the children, including the ones that are still present and unchanged, removed and reloaded. Not efficient certainly, but that's a task for later.

- [x] **Generalizable base piece.** This was possible through a Wisdom-specific version of closures. Originally, I wanted to define the load function of the base piece as an actual closure inside the `Generator` load function, so that it would be able to capture the iterator and index variables from the loop. I scratched this idea however, because I thought it would get too messy if the base piece had a deep component tree, which would be difficult to read since it would all be in a nested function, but more importantly it would need to rebuild the entire closure again for every sibling, every time the `Generator` regenerates. Also, as a minor but still existent issue, the closure would capture _all_ the variables from the `Generator` load function, not just the 2 we actually care about.

  Instead, I opted for another yet another new parameter to every load function: `inputs`. This is an object that inherits values that the parent wants it to inherit, no more and no less. It doesn't mean that the child has to use it, but it is available. Of course, this is only used by `Generator` to pass the index and iterator values to the base piece so that it could resolve to a unique piece from its "twins", but it is available for any future container pieces that need to pass things down for inheritance as well.

- [x] **The generated pieces should be part of the `Generator`'s parent within the DOM.** The `Generator` is a piece in the logical sense, but it should not exist from a layout or visual perspective. For this, there was a very simple solution that I didn't know of before: [CSS `display: contents`](https://css-tricks.com/get-ready-for-display-contents/).

The final config YAML also ended up differing slightly from the goal:

<details>
<summary>Result YAML</summary>

```yaml
states:
  - int:
      id: number
      initialValue: 1
      data:
        maximum: 10
data:
pieces:
  - Button:
      id: 1
      data:
        text: |
          bind
          "Another one!"
        onclick: |
          callback
          $>number + 1
  - Layout:
      id: 1
      data:
        place-x: space-evenly
      pieces:
        - Generator:
            id: 1
            data:
              index: i
              list: |
                bind
                [...Array($<number)]
            base:
              Button:
                id: 2
                data:
                  text: |
                    bind
                    inputs.i
                  onclick: |
                    callback
                    alert("Clicked on " + inputs.i);
```

</details>

---



## Concept 2 - Container pieces

We have the simple pieces of buttons and text, but we need a way to group them. Whether it be to create grid-like systems, swapping systems, or even repeat generation systems, we should support it.

The pieces I want to create for this PoC:
- Section
- View (it already exists, I just need to properly implement it)
- ~~Grid (This will require some CSS stuff too. I won't add more than necessary, but _something_ will have to be there)~~

<details>
<summary>Goal YAML for View and Section</summary>

```yaml
states:
  - int:
      id: order
      initialValue: 0
      data:
        minimum: 0
        maximum: 1

data:
pieces:
  - View:
      id: 1
      data:
        index: |
          bind
          $<order
      pieces:
        - Section:
            id: 1
            data:
            pieces:
              - Text:
                  id: 1
                  data:
                    text: |
                      bind
                      "I'm on top!"
              - Button:
                  id: 1
                  data:
                    text: |
                      bind
                      "Click to swap"
                    onclick: |
                      callback
                      $>order: 1
        - Section:
            id: 2
            data:
            pieces:
              - Button:
                  id: 2
                  data:
                    text: |
                      bind
                      "Click to swap"
                    onclick: |
                      callback
                      $>order: 0
              - Text:
                  id: 2
                  data:
                    text: |
                      bind
                      "I'm on the bottom!"
```

</details>

### Results

> [!NOTE]
> I have excluded `Grid` from this PoC because I realized that it would require an entire scope for just itself, so it will be the next PoC.

In [`0dd52ea`](https://github.com/philipostr/Piecewise/commit/0dd52ea0bc34da83755697a7e4f14053002516e1), there wasn't too much that needed to be done to support `View`s, and much less for `Section`s. Something interesting that needed to be implemented though was event unsubscribing. With the simple goal YAML above it wouldn't be much of an issue, but if we never remove event listeners, they will pile up and make the game very slow. Because the whole idea of `View`s is to remove pieces and add others, potentially repeatedly, we need to remove all the event listeners related to the pieces being removed.

Thankfully, I had the forethought (rarely seen from me) to collect all the callbacks related to a single event, and jumble them all together into a single event listener at the end of each load function. Therefore, it was quite easy to collect removers for all these listeners and return them. Then, when a `View` would remove a piece, it would simply call the returned removers (packaged up into a nice convenient function) and voila!

Something else that was small, but I think opens up Wisdom to some simple features later on that would have been nightmares otherwise, are allowing binding mutations to be done through functions, not just through standard variable assignment. This was useful for mutations to `View`s' index, which now call internal `swapView()` functions rather than doing some roundabout logic to assign a variable that triggers an event to achieve the same objective, or something like that.

---



## Concept 1 - Minimal config language

My goal is to be able to take the starting YAML, and generate static HTML and JS files with equivalent functionality to the manually-written target code (which I created as a template for what the result should probably resemble).

<details>
<summary>Source YAML</summary>

```yaml
Game:
  states:
    - int:
        id: count
        initialValue: 0
        data:
          minimum: 0
          maximum: 15
  pieces:
    - View:
        id: StartScreen
        pieces:
          - Button:
              id: 1
              data:
                text: |
                  "Start Game"
                onclick: |
                  $count=$ count + 1;
          - Text:
              id: 1
              data:
                text: |
                  $count$

```

</details>

<details>
<summary>Target HTML and JS</summary>

**HTML**
```html
<div id="Game"></div>
```

**JS**
```javascript
/* wisdom.js library */

function createIntState(initialValue, data) {
  var state = initialValue;
  var stateId = crypto.randomUUID();

  var subscribe = (callback) => {
    document.addEventListener(stateId, (e) => {
      callback(e.detail.newValue);
    });
  }

  var mutate = (mutation) => {
    let newState = mutation(state);
    if (Object.hasOwn(data, "minimum") && newState < data.minimum) {
      return;
    }
    if (Object.hasOwn(data, "maximum") && newState > data.maximum) {
      return;
    }

    let oldState = state;
    state = newState;

    document.dispatchEvent(new CustomEvent(stateId, {
      detail: {
        newValue: state,
        oldValue: oldState
      }
    }));
  }

  return [subscribe, mutate];
}

function stateSubscribe(state, callback) {
  state[0](callback);
}

function stateMutate(state, mutation) {
  state[1](mutation);
}

/* end of wisdom.js library */



function load_Game() {
  let slf = {
    element: document.querySelector("#Game"),
    states: Object.create(null),
    events: Object.create(null),
  };
  slf.element.innerHTML = '<div id="View$StartScreen"></div>';

  // States
  slf.states.count = createIntState(0, {
    minimum: 0,
    maximum: 15
  });

  load_View$StartScreen(slf);
}

function load_View$StartScreen(parent) {
  let slf = {
    element: parent.element.querySelector("#View\\$StartScreen"),
    states: Object.create(parent.states),
    events: Object.create(parent.events),
  };
  slf.element.innerHTML = '<button id="Button$1"></button><p id="Text$1"></p>';

  load_Buttom$1(slf);
  load_Text$1(slf);
}

function load_Buttom$1(parent) {
  let slf = {
    element: parent.element.querySelector("#Button\\$1"),
    states: Object.create(parent.states),
    events: Object.create(parent.events),
  };
  slf.element.innerHTML = "Start Game";

  slf.element.onclick = function() {
    stateMutate(slf.states.count, (v) => v + 1);
  };
}

function load_Text$1(parent) {
  let slf = {
    element: parent.element.querySelector("#Text\\$1"),
    states: Object.create(parent.states),
    events: Object.create(parent.events),
  };
  slf.element.innerHTML = 0;

  stateSubscribe(slf.states.count, (v) => {
    slf.element.innerHTML = v;
  });
}

load_Game();
```

</details>

### Results

In [`99376e8`](https://github.com/philipostr/Piecewise/commit/99376e8d3efb9d8f96aeaf6a5b0751e3b353dc02), a PoC of the `wisdom` crate was created. It is extremely basic: only buttons and text components, only int states, no styling, no complex container components, only the most minimal settings. But it worked as a fantastic starting point for what game configs and compilation to pure SSG could look like.

**The following is what the final code looked like**

<details>
<summary>Source YAML</summary>

```yaml
states:
  - int:
      id: count
      initialValue: 0
      data:
        minimum: 0
        maximum: 15

data:
pieces:
  - View:
      id: StartScreen
      data:
      pieces:
        - Button:
            id: 1
            data:
              text: |
                bind
                return "Start Game";
              onclick: |
                callback
                $>count + 1
        - Text:
            id: 1
            data:
              text: |
                bind
                return $<count;
```

</details>

<details>
<summary>Target HTML and JS</summary>

**HTML**
```html
<div id="Game"></div>
```

**JS**
```javascript
import * as State from './wisdom-js/state.js';

load_Game();
function load_Game() {
    let slf = {
        element: document.querySelector("#Game"),
        states: Object.create(null),
        events: Object.create(null),
    };

    // States
    slf.states.count = State.createInt(0, {
        minimum: 0,
        maximum: 15
    })

    // Events
    

    // Children
    slf.element.innerHTML = "<div id=\"View$StartScreen\"></div>";
    load_View$StartScreen(slf);
}function load_View$StartScreen(parent) {
    let slf = {
        element: document.querySelector("#View\\$StartScreen"),
        states: Object.create(parent.states),
        events: Object.create(parent.events),
    };

    // States
    

    // Events
    

    // State subscriptions
    

    // Data initializations
    

    // Children
    slf.element.innerHTML = "<button id=\"Button$1\"></button><p id=\"Text$1\"></p>";
    load_Button$1(slf);
    load_Text$1(slf);
}function load_Button$1(parent) {
    let slf = {
        element: document.querySelector("#Button\\$1"),
        states: Object.create(parent.states),
        events: Object.create(parent.events),
    };

    // States
    

    // Events
    

    // State subscriptions
    

    // Data initializations
    slf.element.innerHTML = (() => {
        return "Start Game";
    })();
    slf.element.onclick = () => {
        State.mutate(slf.states.count, (count) =>
            count + 1
        );
    }

    // Children
    
}function load_Text$1(parent) {
    let slf = {
        element: document.querySelector("#Text\\$1"),
        states: Object.create(parent.states),
        events: Object.create(parent.events),
    };

    // States
    

    // Events
    

    // State subscriptions
    State.subscribe(slf.states.count, (count) => {
        slf.element.innerHTML = (() => {
            return count;
        })();
    });

    // Data initializations
    slf.element.innerHTML = (() => {
        return State.snapshot(slf.states.count);
    })();

    // Children
    
}
```
</details>

The formatting of the generated JS could be better, but it doesn't matter practically because this is the final result, and it doesn't need to be readable. This is similar to how an executable is (generally) just unreadable binary; it just doesn't matter, as long as it works and runs properly.

To try something much more complex, but which we still have the means to accomplish, I wanted to create an extremely basic calculator. It's very weird and clunky, but it works.

<details>
<summary>Calculator YAML</summary>

```yaml
states:
  - int:
      id: left
      initialValue: 0
      data:
  - int:
      id: right
      initialValue: 0
      data:
  - int:
      id: op
      initialValue: 0
      data:
  - int:
      id: result
      initialValue: 0
      data:

data:
pieces:
  - Button:
      id: 0
      data:
        text: |
          bind
          "0"
        onclick: |
          callback
          if ($op == 0) {
            $>left * 10 + 0
          } else {
            $>right * 10 + 0
          }
  - Button:
      id: 1
      data:
        text: |
          bind
          "1"
        onclick: |
          callback
          if ($op == 0) {
            $>left * 10 + 1
          } else {
            $>right * 10 + 1
          }
  - Button:
      id: 2
      data:
        text: |
          bind
          "2"
        onclick: |
          callback
          if ($op == 0) {
            $>left * 10 + 2
          } else {
            $>right * 10 + 2
          }
  - Button:
      id: 3
      data:
        text: |
          bind
          "3"
        onclick: |
          callback
          if ($op == 0) {
            $>left * 10 + 3
          } else {
            $>right * 10 + 3
          }
  - Button:
      id: 4
      data:
        text: |
          bind
          "4"
        onclick: |
          callback
          if ($op == 0) {
            $>left * 10 + 4
          } else {
            $>right * 10 + 4
          }
  - Button:
      id: 5
      data:
        text: |
          bind
          "5"
        onclick: |
          callback
          if ($op == 0) {
            $>left * 10 + 5
          } else {
            $>right * 10 + 5
          }
  - Button:
      id: 6
      data:
        text: |
          bind
          "6"
        onclick: |
          callback
          if ($op == 0) {
            $>left * 10 + 6
          } else {
            $>right * 10 + 6
          }
  - Button:
      id: 7
      data:
        text: |
          bind
          "7"
        onclick: |
          callback
          if ($op == 0) {
            $>left * 10 + 7
          } else {
            $>right * 10 + 7
          }
  - Button:
      id: 8
      data:
        text: |
          bind
          "8"
        onclick: |
          callback
          if ($op == 0) {
            $>left * 10 + 8
          } else {
            $>right * 10 + 8
          }
  - Button:
      id: 9
      data:
        text: |
          bind
          "9"
        onclick: |
          callback
          if ($op == 0) {
            $>left * 10 + 9
          } else {
            $>right * 10 + 9
          }
  - Button:
      id: plus
      data:
        text: |
          bind
          "+"
        onclick: |
          callback
          $>op: 1
  - Button:
      id: minus
      data:
        text: |
          bind
          "-"
        onclick: |
          callback
          $>op: 2
  - Button:
      id: mult
      data:
        text: |
          bind
          "*"
        onclick: |
          callback
          $>op: 3
  - Button:
      id: div
      data:
        text: |
          bind
          "/"
        onclick: |
          callback
          $>op: 4
  - Button:
      id: eq
      data:
        text: |
          bind
          "="
        onclick: |
          callback
          if ($op == 1) {
            $>result: $left + $right
          } else if ($op == 2) {
            $>result: $left - $right
          } else if ($op == 3) {
            $>result: $left * $right
          } else if ($op == 4) {
            $>result: $left / $right
          }
  - Text:
      id: left
      data:
        text: |
          bind
          $<left
  - Text:
      id: op
      data:
        text: |
          bind
          if ($<op == 0) {
            return "";
          } else if ($<op == 1) {
            return "+";
          } else if ($<op == 2) {
            return "-";
          } else if ($<op == 3) {
            return "*";
          } else if ($<op == 4) {
            return "/";
          }
  - Text:
      id: right
      data:
        text: |
          bind
          $<right
  - Text:
      id: eq
      data:
        text: |
          bind
          "= " + $<result
```

</details>

> <img width="894" height="424" alt="{7CF66F84-D01F-49DF-97AA-01EBA0047D10}" src="https://github.com/user-attachments/assets/b1457a4f-7164-442c-98cf-8ea91f4b4f7c" />
