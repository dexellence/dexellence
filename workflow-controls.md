# When a page looks ready before its controls work

The [workflow chooser on our homepage](https://dexellence.io/#use-cases) has four options. The first version sent a complete-looking Customer support panel to the browser, then relied on JavaScript to switch between teams. If the app script failed, clicking Finance left the refund example on screen.

We reproduced the behavior by blocking the entry module in a browser test. That gave us a way to test the failure without assuming what went wrong on a particular visitor’s device.

## Let the browser own the choice

The page now sends all four examples. The options are ordinary radio inputs with a shared name. Each label sits next to its example, and CSS hides the examples whose inputs are unchecked.

```css
.choices label:has(input:not(:checked)) + .example {
  display: none;
}
```

The inputs handle touch and arrow keys. The app supplies a default selection and leaves the visitor’s choice alone when JavaScript starts.

## What we tested

- Block the entry script and tap through all four choices. Check the heading and final workflow step each time.
- Delay the script, select Sales, then release it. Verify that Sales stays selected.
- Use the keyboard to select Finance. Check that the contact link still works in the blocked-script test.
- Compare the layout at 390 and 1440 pixels against the previous screenshots.

The tradeoff was 652 extra bytes of Brotli-compressed HTML on the homepage. This approach works well for four short, public examples. It would be a poor fit for a large dataset or private records that require server-side access checks.

[Read about our engineering work](https://dexellence.io/about)
