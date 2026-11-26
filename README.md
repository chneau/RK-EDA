# RK-EDA

Go implementation of the RK-EDA estimation-of-distribution algorithm.

The algorithm builds and samples probabilistic models of candidate solutions across generations. `main.go` runs the experiment and `pkg/` contains the model and sampling code.

## Run

```bash
make run
make test
```

The Makefile builds `bin/app` and the tests exercise the distribution and sampling steps.

## License

MIT
