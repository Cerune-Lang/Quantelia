# Quantelia

[日本語](README.md) | English

Quantelia is an experimental general-purpose numerical computing library for [Cerune](https://github.com/Hokutaka/Cerune).

**Numerical computing you can observe.**

Quantelia aims to make numerical results, computational rules, numerical behavior, and execution paths understandable and verifiable.

## Principles

- **Independent:** Quantelia does not depend on [Nerune](https://github.com/Hokutaka/Nerune) or contain machine-learning-specific concepts.
- **Observable:** Document types, shapes, operation semantics, floating-point behavior, and errors. Provide small reproducible examples.
- **Measurement separated from computation:** Timing and backend benchmarking belong to the host tooling or [Whitebase](https://github.com/Hokutaka/Whitebase), not to Quantelia's core numerical APIs.
- **Incremental:** Clearly distinguish implemented features from plans and check numerical correctness across available Cerune execution paths.

## Current scope

Implemented experimental modules (provisional APIs):

- `src/shape.ceru`: recoverable `ShapeCheck` validation (negative dimension / length mismatch)
- `src/tensor_f32.ceru` / `src/tensor_f64.ceru`: flat-array + shape tensors with `validate`
- `src/linalg.ceru`: deterministic `f64` norms, dot products, row norms, and affine matrix-vector products
- `src/interval.ceru`: sound symmetric hypercube $\ell_1$ affine bounds and multi-stage box propagation
- `src/error_tier.ceru`: IEEE 754 `f64` error tier classification (`ExactZero`, `MachinePrecision`, `WithinTolerance`, `ExceedsTolerance`)

Planned steps include elementwise operations, reductions, matrix multiplication, linear solvers, and basic statistics.

## Try it

Install Cerune, then from the Quantelia repository root (both examples produce identical output across `run`, `run-mir`, `run-mir --ssa`, and `run-vm`):

```sh
cerune check examples/basic_tensor.ceru
cerune run examples/basic_tensor.ceru
cerune check examples/observable_numerics.ceru
cerune run examples/observable_numerics.ceru
cerune run-mir examples/observable_numerics.ceru --ssa
cerune run-vm examples/observable_numerics.ceru
```

## Related projects

- [Cerune](https://github.com/Hokutaka/Cerune): language, intermediate representations, execution and code generation
- [Nerune](https://github.com/Hokutaka/Nerune): machine learning library that may consume Quantelia
- [Whitebase](https://github.com/Hokutaka/Whitebase): backend comparison and benchmarking
- [Tint*](https://github.com/Hokutaka/Tint-St): compiler observability

## Name

Quantelia combines “Quant,” for quantitative computation, and “Camellia,” the flower.

## License

MIT License
