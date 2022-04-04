In order to ensure that the MDAPL notebooks can be used as stand-alone notebooks and to make sure that the HTML output is as rich as possible, the prose in the notebooks is written with the MyST flavour of Markdown (cheatsheet available [here](https://jupyterbook.org/reference/cheatsheet.html)).
On top of that, a couple of other formatting options are supported through the use of Sphinx extensions and/or custom scripting.

## Admonitions

Admonitions are supported by MyST syntax but they are rendered awkwardly in Jupyter, so we use a different approach in the notebooks.
Admonitions are enclosed by HTML comments.
The leading comment is `<!-- begin name [style=] -->` and the trailing comment is `<!-- end -->`.
`name` is the (possibly space-separated) admonition type, which may be one of the supported types (as per [this reference](https://jupyterbook.org/reference/cheatsheet.html#admonitions)), a custom name defined in the preprocessing script, or an arbitrary name.
Arbitrary names must be complemented with the optional `style=` option which defines the style to be used, and which must match one of the available styles [per this reference](https://jupyterbook.org/reference/cheatsheet.html#admonitions).

If a single word, `name` must be lower case and is automatically capitalised in the output.
If `name` contains two or more words (sequences of space-separated characters), the output shows them as-is.

The whole admonition must be contained inside a single cell and the contents inside the two delimiting HTML comments follows this pattern:

 - one “header” line to be displayed in the raw notebooks, e.g. `***Remark***:`;
 - an empty line; and
 - one or more lines of actual content to be displayed inside the admonition.
    - if all content lines are preceded by ` > `, the admonition is displayed as a blockquote in the raw notebook and the blockquote is stripped from the rich HTML output.

**Example**:

```
<!-- begin My Admonition style=remark -->
***My Admonition***:

 > This is my very own admonition!
 >
 > Isn't this neat?
<!-- end -->
```

## Exercises and solutions

Support for exercises and solutions is added through the [`sphinx-exercise` Sphinx extension](https://github.com/executablebooks/sphinx-exercise).
Much like with admonitions, the syntax for exercises and corresponding solutions looks awkward in Jupyter.
Exercises are enclosed between the HTML comments `<!-- exercise label -->` and `<!-- end -->` and exercises are enclosed between the HTML comments `<!-- solution label -->` and `<!-- end -->`.
The `label` defines the anchor used to let solutions refer to their specific exercises.