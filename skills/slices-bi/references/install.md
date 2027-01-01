# Install the SLICES CLI

The packages are on the SLICES index. With [uv](https://docs.astral.sh/uv/):

```bash
uv tool install slices-cli --with slices-cli-bi --index https://doc.slices-ri.eu/pypi/
slices --version
slices bi --help
```

To pin it inside a Python project instead, add this to `pyproject.toml` and run
`uv run --group slices slices ...`:

```toml
[dependency-groups]
slices = ["slices-cli==2026.1.4", "slices-cli-bi==2.2.1", "slices-cli-core==1.2.6",
          "slices-clientlib-bi==6.1.1", "slices-clientlib-core==5.6.0"]

[[tool.uv.index]]
name = "slices"
url = "https://doc.slices-ri.eu/pypi/"
explicit = true    # used only for the packages below

[tool.uv.sources]
slices-cli = { index = "slices" }
slices-cli-bi = { index = "slices" }
slices-cli-core = { index = "slices" }
slices-clientlib-bi = { index = "slices" }
slices-clientlib-core = { index = "slices" }
```
