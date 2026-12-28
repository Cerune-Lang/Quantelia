# Check the results of numerical calculations

[日本語](observability.ja.md)

Run the same input through IR, MIR, SSA and the VM. Compare all four outputs with each other and with a known answer.

| Example | What to check |
| --- | --- |
| [Basic tensor](../../examples/basic_tensor.ceru) | A 2 × 2 table has two axes and four elements. |
| [Shape limits](../../examples/shape_limits.ceru) | Compare the element count or the failing axis with the expected result. |
| [Numerical operations](../../examples/observable_numerics.ceru) | After dot products, matrix products, interval propagation and error classification, the line after `ALL_QUANTELIA_CHECKS_OK:` reads `true`. |
| [Square roots and lengths](../../examples/norm_limits.ceru) | All 22 checks pass, including the second row, empty vectors, infinities and NaN. |

Run the [verification script](../../scripts/verify_ci.py) from the repository root with Cerune and Python 3 installed. It checks each source, compares the four outputs and looks for the expected text.

```sh
python scripts/verify_ci.py --links --cerune cerune
```

## Use a 3–4–5 triangle to spot errors

Scale a right triangle with sides 3, 4 and 5 by `1e-200`. Squaring the two short sides directly in `f64` rounds both squares to zero. Even if all four routes return zero, comparing the result with `5e-200` reveals the error.

1. [l2_norm_f64](../../src/linalg.ceru) finds the largest magnitude in the vector. `row_l2_norm_f64` considers only the selected row. In this example the largest magnitude is `4e-200`.
2. Divide each component by that magnitude and add the squares from left to right. Here the sum is `0.75² + 1² = 1.5625`.
3. Multiply the square root, `1.25`, by `4e-200` to restore the original units. This also avoids overflowing individual squares for large inputs. The final length can still overflow to positive infinity.

For a positive finite input, `sqrt_f64` scales by powers of four into [1, 4). Starting at 2, it averages the current guess with the scaled input divided by the guess. It stops after seven iterations or when the guess stops changing, then restores the scale.

| Input | Result |
| --- | --- |
| Square root of a nonpositive value | Positive zero, as before |
| Square root of positive infinity or NaN | Same class as the input |
| Empty or all-zero vector | Positive zero |
| Any NaN component, even alongside infinity | NaN |
| One or more infinite components and no NaN | Positive infinity |

For a positive finite expected value, this example checks that the result divided by that value lies within `1 ± 1e-15`. Longer vectors can accumulate more rounding error.

## Add a numerical example

Record element types, shapes, counts, evaluation order and tolerance. For a recoverable error, check that the caller can locate the offending input. Include checks for NaN, infinity and signed zero where relevant. When displaying intermediate values, compare the result with the same computation without those displays. Measure compilation, input preparation and computation separately.
