# Knit Studio for developers

Requires Python 3.10+.

```bash
pipx install "knit-studio[desktop] @ git+https://github.com/merlinyx/knit-studio.git"
knit-studio            # opens in its own window
knit-studio --browser  # or in your web browser
```

Or work from a clone:

```bash
git clone https://github.com/merlinyx/knit-studio.git
cd knit-studio
python -m venv .venv
.venv/bin/pip install -e ".[desktop]"
.venv/bin/knit-studio
```

Without the `desktop` extra, `knit-studio` opens in the browser. The Python
package is `spacer_pipeline`, and the pipeline's command-line tool is
`spacer-plan`.

## Recipes

The app saves every job as a recipe: one JSON file with the pipeline
(`spacer` or `tube`), the image settings (`image`: keyword arguments of
`image_to_plan` / `tubular_plan`), the compiler settings (`compile`: fields of
`CompileConfig` / `TubularConfig`, with carrier groups as lists such as
`[2, 4]` for plating), tube `sections` and `holes`, and the image itself,
embedded as `image_data`, or given as an `image_path` relative to the recipe.
To run one without the app:

```bash
spacer-plan run my-design-recipe.json --output-dir out/ --dat   # --dat needs Node.js
```

`spacer_pipeline.recipe.run_job()` is the shared entry point for the app and
the command line. `tests/test_recipe.py` checks that it produces exactly the
same `.k` files as the original `image` / `compile` / `tube-preview` /
`tube-compile` commands.

## Adding settings

The app builds its forms from the code. Any new keyword argument of
`image_to_plan` / `tubular_plan`, or new field of `CompileConfig` /
`TubularConfig` / `FlapBindOffConfig`, appears automatically under *More
settings*. To give it a label, help text, group or widget, add an entry in
`HINTS` in `src/spacer_pipeline/settings_schema.py`. Built-in presets live in
`src/spacer_pipeline/studio/presets.json`.

## .dat conversion

`src/spacer_pipeline/studio/static/vendor/knitout-to-dat.js` is an unmodified
copy of the upstream knitout-backend-swg converter (see `THIRD_PARTY/`). The
app runs it inside its own window, so designers do not need Node. The command
line runs it with Node.

## Releasing

Pushing a version tag builds the Mac (Apple Silicon and Intel) and Windows
apps on GitHub Actions and attaches them to a GitHub release:

```bash
git tag v0.2.0 && git push origin v0.2.0
```

To build locally, run `pip install -e ".[build]"` and then
`pyinstaller packaging/knit-studio.spec --noconfirm`. The output goes to
`dist/`. To debug a packaged app, set `KNIT_STUDIO_DEBUG=1`. Requests and a
stack dump then go to the log.


For how the pipeline itself works, see [PIPELINE.md](PIPELINE.md).
