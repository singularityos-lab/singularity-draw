# singularity-draw

> [!IMPORTANT]
> Report bugs and request features in the
> [Singularity Desktop tracker](https://github.com/singularityos-lab/singularity-desktop/issues/new/choose).

Draw for the [Singularity Desktop Environment](https://github.com/singularityos-lab): draw diagrams, flowcharts and vector graphics.

## Requirements

- [Meson](https://mesonbuild.com/) ≥ 1.0
- [Foundation](https://github.com/mirkobrombin/foundation) compiler
- libxml-2.0, zlib, sqlite3
- [libsinty](https://github.com/singularityos-lab/libsinty) and [Sit](https://github.com/singularityos-lab/sit)

## Build & Install

```sh
meson setup build
meson compile -C build
meson install -C build
```

## Third-party code

- `draw/src/io_vsd.fn`: the Visio VSD reader is derived from [libvisio](https://git.libreoffice.org/libvisio) and stays under the Mozilla Public License 2.0, as stated in the file.
- `draw/src/model_routequeue.fn`: the order of equal routes is derived from the priority queue of [libgee](https://gitlab.gnome.org/GNOME/libgee), under the GNU Lesser General Public License 2.1 or later.
- `tests/fixtures/vsd/*.vsd` and `tests/fixtures/vsdx/poi/*.vsdx`: test documents from the [Apache POI](https://github.com/apache/poi) test data, under the Apache License 2.0, see [tests/fixtures/LICENSE.Apache-2.0](tests/fixtures/LICENSE.Apache-2.0).

## License

GPL-3.0-only - see [LICENSE](LICENSE).

## Use of Generative AI

Maintainers may use generative AI tools as assistants while working on singularity-draw. Non-trivial assisted commits disclose the tool, model, and scope of the work.

AI tools may assist with code comments, documentation, repetitive code, and issue triage. Maintainers make project decisions and review every assisted change before it is merged.

Use these trailers for non-trivial assisted commits:

```plain
Assisted-by: <tool>:<model-version>
AI-Scope: <what the tool generated and the prompt or a short prompt summary>
```

Single-line completions, renames, and formatting changes do not need trailers.

Coding agents must also follow [AGENTS.md](AGENTS.md) before changing files,
creating commits, or opening pull requests.
