# be-greifen

## Rebuilding styles.css

After adding/changing Tailwind classes in `index.html`, rebuild the stylesheet with the [standalone Tailwind CLI](https://github.com/tailwindlabs/tailwindcss/releases) (no Node/npm required):

```
tailwindcss -i tailwind-input.css -o styles.css --minify
```