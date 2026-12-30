# clangd setup for WPILib C++ (Windows, VS Code)

clangd gives VS Code autocomplete, error squiggles and go-to-definition for C++.
Run all commands in the VS Code terminal, from the project's root folder (the one containing `build.gradle`).

## Once per computer

1. **Install the VS Code extension.** Press `Ctrl+Shift+X`, search for **clangd** (publisher: LLVM) and click **Install**.
2. **Install the clangd program.** The extension doesn't work without it.

   ```powershell
   winget install --id LLVM.clangd -e --source winget
   ```

3. **Close every VS Code window and open it again.** Reload Window isn't enough here: VS Code only finds newly installed programs after a full restart.

## Once per project

1. **Turn off Microsoft's C++ IntelliSense** so it doesn't conflict with clangd. Add this inside the `{ }` in `.vscode/settings.json`, with a comma after the line before it:

   ```json
   "C_Cpp.intelliSenseEngine": "disabled"
   ```

2. **Create a file named `.clangd`** next to `build.gradle`, containing:

   ```yaml
   CompileFlags:
     CompilationDatabase: build/TargetedCompileCommands/linuxsystemcoredebug
   ```

   This path is for WPILib 2027 (Systemcore). For other versions, do the next section first, then use whichever folder ending in `debug` appears in `build/TargetedCompileCommands`.

Commit both files so teammates get them too.

## After cloning, and whenever the build changes

Do this after cloning the project, adding a `.cpp` file, adding a vendor library, or updating WPILib:

1. Generate the compile flags:

   ```powershell
   .\gradlew generateCompileCommands
   ```

2. Press `Ctrl+Shift+P` and run **clangd: Restart language server**.

The generated files are in `build/`, which Git ignores, so each person has to run this on their own computer.

## Check that it works

Open `src/main/cpp/Robot.cpp`. There should be no red squiggles on the `#include` lines, and `F12` on `CommandScheduler` should open its header.

## If it doesn't

| Problem | Fix |
|---|---|
| "The 'clangd' language server was not found" | Run `clangd --version` in a new terminal. If it fails, redo the `winget` step. If it works, fully restart VS Code. |
| `wpi/...` or standard headers not found | Run `.\gradlew generateCompileCommands` again, restart the language server, and check that the folder named in `.clangd` exists. |
| `catch2/...` not found in `src/test` | Expected: the generated flags don't cover test files. It doesn't affect your robot code. |
