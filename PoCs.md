# Static site generation

## Concept 1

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