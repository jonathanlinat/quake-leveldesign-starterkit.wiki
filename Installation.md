| 💬 Do You Need Support? |
| ----------------------- |
| [![](https://dcbadge.vercel.app/api/server/dh29D3kqrM?style=plastic)](https://discord.gg/dh29D3kqrM) |

### Software Requirements

* A legitimate copy of Quake [[Steam](https://store.steampowered.com/app/2310)] [[Good Old Games](https://www.gog.com/game/quake_the_offering)]
* For **Microsoft Windows** users:
  - Microsoft Visual C++ Redistributable for Visual Studio 2015, 2017 and 2019 [[x64](https://aka.ms/vs/16/release/vc_redist.x64.exe)]

### Download

Get the [latest ZIP release](https://github.com/jonathanlinat/quake-leveldesign-starterkit/releases) and extract its contents into a directory, likely named `quake-leveldesign-starterkit-<date>-<os>`.

### First Setup

Find and open the `quake-leveldesign-starterkit-<date>-<os>` directory in your files explorer.

Create two new directories:

* An `id1` directory within the `game` directory.
* A `maps` directory inside the `id1` directory for saving compiled maps.
* A `working` directory at the root, which will remain empty until the `ericw-tools` compiler is utilized, and where the MAP and other related files will be hosted.

Lastly, from your original Quake game installation, copy the `pak0.pak` file into the `id1` directory. These files are necessary to test your map using `Ironwail`.

> [!NOTE]
> These instructions are also applicable to other expansions and modifications.

Here is what you should have at the end of the process:

```text
.
├── extras/
├── game/
│   └── id1/
│       ├── maps/
│       └── pak0.pak
├── level-editor/
├── working/
└── tools/
```

> [!WARNING]
> Users on Unix systems need to grant execution rights to binaries.
>
> To set execution permissions recursively from the **QLDSK** directory, execute this command in your Terminal: `find . -type f -exec sh -c 'file -b "{}" | grep -q "^ELF"' \; -exec chmod +x "{}" \;`.