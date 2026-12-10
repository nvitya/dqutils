# `vscope_data` module

Use `vscope_data` to read, edit, and write vscope recordings. The filename
extension selects the format. `.bscope` uses binary sample blocks, and
`.vscope` uses JSON with pipe-separated sample values. The binary codec
supports little-endian hosts.

```dq
use vscope_data

func *Main():
    var scope <- OScopeData()
    scope.LoadFromFile('u0_iac.bscope')
    var voltage : OWaveData = scope.waves[0]
    voltage.name = 'Voltage'
    scope.SaveToFile('renamed.vscope')
endfunc
```

Access the zero-based waves through `scope.waves[index]` or add one with
`scope.AddWave(name, seconds_per_sample)`. Each wave stores its samples in
`data` as `float64`. In binary files, the on-disk values are converted using
`bin_storage_type` and `raw_data_scale`. New waves default to 64-bit floats and
a raw scale of 1.

From this package's `examples` directory, run `dq-run u0_iac_rms.dq` to create
`u0_iac_rms.bscope`. It appends a trailing one-cycle RMS trace for each original
wave using a 20 ms window. Each output point is timestamped at the last input
sample in its window.
