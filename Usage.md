# Usage
```
qflex <circuit_filename> <ordering_filename> <grid_filename> [<initial_conf> <final_conf> <verbosity_level> <memory_limit>]
qflex -c <circuit_filename> -o <ordering_filename> -g <grid_filename> [--initial-conf=<initial_conf> --final-conf=<final_conf> --verbosity=<verbosity_level> --memory=<memory_limit>]
qflex (-h | --help)
qflex --version
```

### Options
```
-h,--help                              Show this help.
-c,--circuit=<circuit_filename>        Circuit filename.
-o,--ordering=<ordering_filename>      Ordering filename.
-g,--grid=<grid_filename>              Grid filename.
-v,--verbosity=<verbosity_level>       Verbosity level.
-m,--memory=<memory_limit>             Memory limit [default: 1GB].
--initial-conf=<initial_conf>          Initial configuration.
--final-conf=<final_conf>              Final configuration.
--version                              Show version.
```