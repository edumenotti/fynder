# Installation

fynder needs Python {{ requires_python }}.
We recommend [uv][], which installs Python for you and keeps each project’s dependencies in their own virtual environment.

<!--
## PyPI

Install the latest release from [PyPI][]:

:::::{tab-set}
::::{tab-item} uv
:sync: uv

```bash
uv add fynder
```

::::

::::{tab-item} Pip
:sync: pip

```bash
pip install fynder
```

::::
:::::

[pypi]: https://pypi.org/project/fynder
-->

## Development version

Install the latest development version from GitHub:

:::::{tab-set}
::::{tab-item} uv
:sync: uv

```bash
uv add git+https://github.com/edumenotti/fynder.git
```
::::

::::{tab-item} Pip
:sync: pip

```bash
pip install git+https://github.com/edumenotti/fynder.git
```
::::
:::::

To work on fynder itself, see {doc}`contributing`.

[uv]: https://docs.astral.sh/uv/
