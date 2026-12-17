# Check the offline analytics demo

For the code path behind this check, see the [walkthrough](query-pipeline.md).

1. Start the app using the README and keep the demo in offline mode.
2. Ask the example question about average attendance per section of CS2101. Inspect the proposed SQL, returned columns, and audit trace.
3. Ask a question unrelated to the dataset. Inspect the routing decision and compare it with the attendance question.
4. Run the built-in evaluation in offline mode and record the observed results separately from any optional model run.

## Expected result

The in-scope question should produce a grounded result for the demo dataset. The out-of-scope question should be stopped by the router. The two traces should make the different outcomes visible.

## References

- [Evaluation entry point](../backend/evaluation.py)
