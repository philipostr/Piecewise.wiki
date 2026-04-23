# Building a game

In order to figure out what the game engine should be like, I have to imagine what building a game in it would require. I came up with a component-tree architecture that the Piecewise user can use to create components for the game, and edit their settings individually. The components can also be placed and visually edited in a staging area, but let's ignore that for now.

---

**Example:**
```
Window
|_ states
   |_ bool (is_game_started)
|_ events
|_ subcomps
   |_ View (Start Screen)
      |_ ...
   |_ View (In Game)
      |_ ...
```

Logic would dictate updates to the components, for example `is_game_started` would decide whether `View (Start Screen)` or `View (In Game)` would be visible.

---

Now that there's a basic idea of what a game would look like internally, what's next?

# Compiling the game

## Steps
1. User creates game in Piecewise
1. Piecewise converts component tree into a .sabi file
1. .sabi file gets compiled into Svelte
1. Svelte gets compiled into highly-optimized reactive JS
1. Host on GitHub Pages

## Explanation

My first instinct is to compile games into pure JS such that it could be "hosted" on GitHub Pages for simplicity. Therefore, the end goal is vanilla HTML CSS and JS.

Now for how to get there. The component tree needs to be saved into some sort of clear, flexible, but well-scoped file. The best ways to do that are either data object files (JSON, YAML, etc.), or an internal language. I felt that an internal language would be more fun to implement, so that's my decision for now. I'm still working on what it would look like, but I want it to be a `.sabi` file (no particular reason, just thought it was nice).

But now we need to compile this structured language into something legitimate. We could of course go straight to JS, but that would be reinventing the wheel (A LOT), and is an whole other can of worms to open. Therefore, I think that trying to compile into Svelte, which is designed with reactivity in mind AND itself compiles into very well optimized JS, is an interesting option.

