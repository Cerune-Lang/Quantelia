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

- `src/shape.ceru`: recoverable `ShapeCheck` validation (negative dimension, element count overflow, or length mismatch)
- `src/tensor_f32.ceru` / `src/tensor_f64.ceru`: flat-array + shape tensors with `validate`
- `src/linalg.ceru`: deterministic `f64` norms, dot products, row norms, affine matrix-vector products, and matrix multiplication
- `src/interval.ceru`: sound symmetric hypercube $\ell_1$ affine bounds and multi-stage box propagation
- `src/error_tier.ceru`: IEEE 754 `f64` error tier classification (`ExactZero`, `MachinePrecision`, `WithinTolerance`, `ExceedsTolerance`)

Planned steps include elementwise operations, reductions, linear solvers, and basic statistics.

## Check a tensor's element count

Create a tensor with `from_data`, then call `validate`. For a two-row, three-column table with shape `[2, 3]`, six values yield `Valid{numel: 6}`. Five yield `LengthMismatch{expected: 6, actual: 5}`. Read the count directly from `Valid` or call `numel` on a validated tensor.

The [shape limits example](examples/shape_limits.ceru) shows how to check large dimensions. The first negative dimension takes priority. Otherwise, any zero dimension gives a count of zero, even after a large prefix. An empty shape represents a scalar with one element.

For `[4611686018427387904, 2]`, the product exceeds the `i64` maximum by one. Add the new `ProductOverflow { axis, partial, dimension }` variant to exhaustive matches on `ShapeCheck`. Its fields identify the zero-based axis, the product so far, and the factor that would exceed the limit. The validator compares the count with the data length once it has a representable result.

## Try it

Install Cerune, then from the Quantelia repository root (each example produces identical output across `run`, `run-mir`, `run-mir --ssa`, and `run-vm`):

```sh
cerune check examples/basic_tensor.ceru
cerune run examples/basic_tensor.ceru
cerune run examples/shape_limits.ceru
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
