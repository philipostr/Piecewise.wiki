# Static site generation

## Concept 1

My goal is to be able to generate the following static HTML and JS files from some starting YAML.

<details>
<summary>HTML and JS</summary>

**HTML**
```html
<div id="Game"></div>
```

**JS**
```javascript
function load_Game() {
  let game = {
    element: document.querySelector("#Game"),
    states: {},
    events: {},
  };
  game.element.innerHTML = '<div id="View$StartScreen"></div>';

  load_View$StartScreen(game);
}

function load_View$StartScreen(parent) {
  let view = {
    element: parent.element.querySelector("#View\\$StartScreen"),
    states: {},
    events: {},
  };
  view.element.innerHTML = '<button id="Button$1">Start Game</button><p id="Text$1">0</p>';

  load_Buttom$1(view);
  load_Text$1(view);
}

function load_Buttom$1(parent) {
  let button = {
    element: parent.element.querySelector("#Button\\$1"),
    states: {},
    events: {},
  };

  button.element.onclick = function() {
    document.dispatchEvent(new Event("increment"));
  };
}

function load_Text$1(parent) {
  let text = {
    element: parent.element.querySelector("#Text\\$1"),
    states: {},
    events: {},
  };
  let value = 0;

  document.addEventListener("increment", (e) => {
    text.element.innerHTML = ++value;
  });
}

load_Game();
```
</details>