# AGENTS.md

Guidance for coding agents working in this repository.

## Project overview

A small Java Swing BattleShip game played on a 5x5 grid. The entry point is
src/main/java/Application.java.

## Layout

- src/main/java/beans: game model. BattleShipGame, BattleShipGrid, Ship, Cell,
  GridCell, plus enums and constants such as ShipOrientations, ShipDimensions,
  GameMessages and GridCellDisplayValues.
- src/main/java/controller: BattleShipGameController connects the game model
  and the view.
- src/main/java/ui: Swing view classes. BattleShipMainFrame,
  BattleShipMainPanel, GameInfoPanel and GridCellButton.

## Build and run

The source root is the repository root, because classes declare packages such
as main.java.beans. Run these commands from the repository root:

    mkdir -p out
    javac -d out $(find src -name '*.java')
    java -cp out main.java.Application

The out/ directory is already in .gitignore. There is no Maven, Gradle, or
other build tool, and there is no test suite. Do not add one unless asked.

## Conventions

- Follow the existing style: four-space indent and a Javadoc author header on
  each class.
- Use the main.java.* package prefix.
- Do UI work on the Swing event thread through SwingUtilities.invokeLater.
- Put user-facing strings in GameMessages.

## Do not commit

Do not commit .idea/, BattleShip.iml, out/, or .DS_Store.

## Testing

No tests exist. For a change, make sure the code compiles cleanly and, when a
display is available, launch the game manually.
