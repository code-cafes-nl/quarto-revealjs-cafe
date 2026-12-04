# CAFE presentation template

Want your presentation to match your website (assuming you used the [website template](https://github.com/code-cafes-nl/website_template))?

Apply this extension to your Quarto presentations.

![](screenshot.png)

## Usage

Must have [Quarto](https://quarto.org/docs/get-started/) installed.

Add the extension to an existing presentation:

```
quarto add code-cafes-nl/quarto-revealjs-cafe
```

or create a new presentation using the extension:

```
quarto use template code-cafes-nl/quarto-revealjs-cafe
```

Render to template: `quarto render <slides>.qmd --to cafe-revealjs`

To change the colours, go to *_extensions/cafe/code-cafe.scss* and change the `$primary` and `$secondary` values.
