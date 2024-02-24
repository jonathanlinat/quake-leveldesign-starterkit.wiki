### Quake

1. Locate and open the `quake-leveldesign-starterkit-[date]-[os]` directory in your file explorer.
2. Create three new directories:
   - An `id1/` directory inside the `tools/ironwail/` sub-directory.
   - A `maps/` directory within the `tools/ironwail/id1/` sub-directory to store compiled maps.
   - A `working/` directory at the root level and a sub-directory named `quake/` inside it.
      * This sub-directory will host `.map` files and other related files once the `level-compiler/` binaries are used.
3. Copy the `.pak` file(s) from your Quake game installation and paste them (it) into the `tools/ironwail/id1/` sub-directory:
   - `pak0.pak` and `pak1.pak` from the original game release.
   - `pak0.pak` from the re-release.

> [!NOTE]
> These instructions also apply to other expansions and modifications.

Your directory structure should look like this:

```text
.
├── extras/
├── level-compiler/
├── level-editor/
├── working/
|   └── quake/
└── tools/
    └── ironwail/
        └── id1/
            ├── maps/
            ├── pak0.pak
            └── (pak1.pak)
```

> [!WARNING]
> For Unix system users: Grant execution rights to binaries.
>
> To set execution permissions recursively from the **QLDSK** directory, execute the following command in your Terminal: `find . -type f -exec sh -c 'file -b "{}" | grep -q "^ELF"' \; -exec chmod +x "{}" \;`.

#### Configure the Quake Game Profile

1. Open `TrenchBroom`.
1. In the `Welcome to TrenchBroom` window, click `New map...`.
1. In the `Select Game` window, click `Open preferences...`.
1. Select the `Quake` profile in the `Games` tab of the `Preferences` window.
1. Set the `Game Path` to `/path/to/quake-leveldesign-starterkit-[date]-[os]/tools/ironwail/`.
1. Click `Configure engines...`.
1. Add a new profile by clicking the `+` button.
1. Set `Name` to `Ironwail`.
1. Set `Path` to `/path/to/quake-leveldesign-starterkit-[date]-[os]/tools/ironwail/ironwail(.exe)`.
1. Click `Close`.
1. Leave the `Compilation Tools` fields empty.
1. Click `Apply`, then `OK`.
1. Select the `Quake` profile in the `Select Game` window.
1. Keep `Map Format` as `Valve`.
1. Click `OK`.

A new document is now open for mapping.

#### Set Up the Compiler

1. Save the document in `/path/to/quake-leveldesign-starterkit-[date]-[os]/working/quake/`. Name it as you wish.
1. Click on the `Run` menu.
1. Select `Compile Map...`.
1. In the `Compile` window, add a new profile by clicking the `+` button.
1. Set `Name` to `Compile`.
1. Set `Working Directory` to `${MAP_DIR_PATH}`.
1. Add an `Export Map` task profile by clicking `+`.
1. Set `Field Path` to `${WORK_DIR_PATH}/${MAP_BASE_NAME}-compile.map`.
1. Add a `Run Tool` task profile for each of the following tools, setting `Tool Path` to the respective paths in `/path/to/quake-leveldesign-starterkit-[date]-[os]/level-compiler/`:
   - `qbsp(.exe)` with `Parameters`: `-nocolor ${MAP_BASE_NAME}-compile.map ${MAP_BASE_NAME}.bsp`.
   - `vis(.exe)` with `Parameters`: `-nocolor ${MAP_BASE_NAME}.bsp`.
   - `light(.exe)` with `Parameters`: `-nocolor ${MAP_BASE_NAME}.bsp`.
   - `bspinfo(.exe)` with `Parameters`: `${MAP_BASE_NAME}.bsp`.
1. Enable `Stop on nonzero error code` for each tool.
1. Add a `Copy Files` task profile for each of the following files, setting `Target Directory Path` to `${GAME_DIR_PATH}/${MODS[-1]}/maps`:
   - `Source File Path` to `${WORK_DIR_PATH}/${MAP_BASE_NAME}.bsp`.
   - `Source File Path` to `${WORK_DIR_PATH}/${MAP_BASE_NAME}.lit`.
1. Ensure the tasks are all enabled.
1. Click `Compile` and verify that everything works and the document compiles successfully.
1. Click `Launch...`.
1. In the `Launch Engine` window, set `Parameters` to `-basedir /path/to/quake-leveldesign-starterkit-[date]-[os]/tools/ironwail/ +map <name-of-the-saved-document>`.
1. Click `Close`.

Congratulations! You are now ready to start mapping.