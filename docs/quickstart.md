# Quickstart

fynder works on {class}`~anndata.AnnData` objects: {mod}`fynder.pp` preprocesses them, {mod}`fynder.tl` computes on them and {mod}`fynder.pl` plots them.

```python
import numpy as np
from anndata import AnnData

import fynder

adata = AnnData(np.random.normal(size=(20, 10)))

fynder.pp.basic_preproc(adata)
fynder.tl.basic_tool(adata)
fynder.pl.basic_plot(adata)
```

The {doc}`tutorials <notebooks/example>` go into more detail and the {doc}`API reference <api>` lists every function.
