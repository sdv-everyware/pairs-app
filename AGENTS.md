# pairs-app: the guide for coding agents

A memory game for the hallway panel. It is one EveryWare app: a harry app on the EveryWare UI library, its own git repository
in the tree at `packages/services/display_safety/utils/pairs-app`. The project's guide (the
repositories, every skill, the rules for every change) is
`vendor/sdv-everyware/everyware/AGENTS.md`: read it first.

## What is where

| Path | What |
|---|---|
| `design/pairs-patch.js` | the screen: Library components in slots under `#pairs-root`, named `#pairs/...` |
| `design/weather-pictures.js` | the app's own pictures of the weather, the set `#pairs-weather` |
| `design/build.sh` | builds the design: `design/pairs.fig` and `data/pairs.dcf` |
| `data/pairs.dcf` | the design the app loads; committed |
| `src/ui_model.rs` | the names of the design the code writes to or taps |
| `src/state.rs, actions.rs, presenter.rs` | the state, what a gesture or the data changes, the state to the screen |
| `src/house_link.rs` | the house's data from the dashboard bundle (binder, `IScreenLink`, through everyware's `interfaces/screen/link`; one app at a time serves the name) |
| `src/game.rs` | the rules of a round, pure, with host tests (`pairs_app_game_test`) |
| `src/weather.rs` | the face of the weather now (the joker) and each face's picture |

## The rules of an app

- **Library components only on the screen.** A new kind of control is a new library component
  (the `ui-component` skill): stop and ask the user, do not draw it in the patch.
- **What the app shows that is its own is the app's:** its pictures are a component set of its
  design, its type in the code implements `Component` with `ComponentKind::App` and `Slotted`.
  Nothing of an app goes into the UI library, also not under a generic name.
- **A bundle sends information; how it looks is decided here** (the presenter and the modules it
  uses), not in a bundle and not in the library.
- **The design's names are a contract** with `src/ui_model.rs`: change both in one commit.
- **Nothing hidden in the design** (a hidden layer never reaches the device): hide with
  `slot_shown`, `grid_shown` or an opacity.
- **Rules that need no screen** (a game, a calculation) are a module of their own with host
  tests.

## Commands

```bash
# the design: the Library, this app's .fig (design/, in git: what a designer opens) and data/pairs.dcf
packages/services/display_safety/utils/pairs-app/design/build.sh
# the app, for the RB3 (from the tree's top)
bash -c 'source device/rb3/sdv_media_db845c/tools/env.sh >/dev/null 2>&1; m pairs_app'
```

Running it on the RB3, a screenshot and a tap for a test: the `new-app` skill
(`vendor/sdv-everyware/ui-lib/skills/new-app/SKILL.md`), steps 7 and 8. After a design build give
the user the full path of the built `.fig` (the script's last line).

A change lands through its own branch, a review by another agent and the user's word
(`vendor/sdv-everyware/everyware/AGENTS.md`, "How a change lands"; `scripts/feature.sh` there).
The hooks in `scripts/git-hooks/` refuse a commit on `main`, by an author other than the one set in
the repository (or with none set there), with something private in it, or with a message
that the person's own file `~/.config/everyware/commit-words` refuses (`vendor/sdv-everyware/everyware/scripts/setup-agents.sh`
installs them).
