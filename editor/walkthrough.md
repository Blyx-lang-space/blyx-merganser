## Measure a loss that recovered before the final observation

Returns [deepest fractional loss, peak index, trough index, longest underwater spell, limit breached]. Durations count observations, not calendar days. Invalid arguments and nonfinite results return an empty vector.

1. Open an empty file named `merganser-demo.blyx`.
2. Type `blyx-merganser-demo` and select **Merganser — runnable example**. You can also use **Snippets: Fill File with Snippet**.
3. Choose **Blyx: Run File** from the command palette. Change an argument near the end of `fn main()` to try another input.

Expected output

```text
0.25
0
2
2
1
```

[Work through the example in the browser](https://www.blyx-lang.space/play?example=package-merganser)
