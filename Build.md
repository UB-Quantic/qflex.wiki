## CTE-POWER

### Prerequisites
  - C++17 compiler (`gcc/9.2.0`)
  - BLAS library (`openblas` or if compiled with `icpc`, `mkl` may be used)
  - Python distribution (e.g. `anaconda3/2020.02`)
```
module load gcc/9.2.0 openblas anaconda3/2020.02
```

The CTE-POWER has no outgoing connections so no pip cannot download the required packages. The solution is to download the packages in your current computer, upload them and install them locally.

On your host,
```
pip download -r scripts/requirements.txt -d .pip
```

On the cluster,
```
conda create --name qflex --offline
conda activate qflex
pip install -r scripts/requirements.txt --no-index -f .pip
```

You may delete the `.pip` folder and all its content after this steps.

### Checkout to the `cte-power` branch

There is an x86 optimization flag (`-march=native`) that breaks the compilation in POWER9. This branch replaces it with its equivalent flag (`-mcpu=native`). Work is underway for conditional compilation.
```
git checkout cte-power
```

### Compile
```
autoreconf -i
autoconf
./configure
make -j8
```

If you want to run the tests,
```
make run-tests
```