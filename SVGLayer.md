# SVG layer

## Important file preparation

* The `svg` element must have a properly set `viewbox` attribute.

## Mechanism

1. The `.svg` file is __loaded by the worker__.
2. The worker looks for elements with `style` and `id` attributes.
3. The worker broadcasts the loaded (string representation of SVG XLM) and extracted (styles) information.
