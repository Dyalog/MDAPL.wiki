In order to ensure that the MDAPL notebooks can be used as stand-alone notebooks and to make sure that the HTML output is as rich as possible, the prose in the notebooks is written with the MyST flavour of Markdown (cheatsheet available [here](https://jupyterbook.org/reference/cheatsheet.html)).
On top of that, a couple of other formatting options are supported through the use of Sphinx extensions and/or custom scripting.

## Admonitions

### Format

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

### Example

```
<!-- begin My Admonition style=remark -->
***My Admonition***:

 > This is my very own admonition!
 >
 > Isn't this neat?
<!-- end -->
```

## Exercises and solutions

### Format

Support for exercises and solutions is added through the [`sphinx-exercise` Sphinx extension](https://github.com/executablebooks/sphinx-exercise).
Much like with admonitions, the syntax for exercises and corresponding solutions looks awkward in Jupyter.
Exercises are enclosed between the HTML comments `<!-- exercise label -->` and `<!-- end -->` and solutions are tagged with `<!-- solution label -->` preceding the “solution header”.
`label` defines the anchor used to let solutions refer to their specific exercises. To **prevent collision with other anchors**, consider using a label prefix like `ex-`.

The content within the delimiters must be in a single cell and follows a structure similar to that of admonitions:

 - one “header” line, typically with a manual exercise number, e.g., `***Exercise 13***:`;
 - one blank line; and
 - one or more lines containing the exercise itself.

Unlike admonitions, exercises **cannot** be written inside blockquotes.

### Example

````
<!-- exercise ex-depth -->
***Exercise 13***:

Compute the depth of the results of the following APL expressions:

```APL
0
⍳10
(1 2 3)(4 5 6)
```

You can check your answers by making use of the function _depth_ `≡`.
<!-- end -->
````

````
<!-- solution ex-depth -->
***Solution 13***:

We can just check the results in the session:

```APL
      ≡0
0
      ≡⍳10
1
      ≡(1 2 3)(4 5 6)
2
```
````

### Adding exercise examples with the solution

It may be helpful to include a couple of solution examples for the readers to verify their code.
Cells that contain the output as if the correct solution had already been implemented can be tagged with `skip-execution` to prevent the build system to re-run those cells.

For example, if the book has an exercise asking the reader to implement a function `Inc` that adds 1 to the input argument, the following cells may look like:

```APL
      Inc 1
2
```
```APL
      Inc ¯10
¯9
```

However, if those cells are left as-is, the build system will run the notebook in sequence and will throw errors upon reaching those cells because `Inc` hasn't been defined yet.
That is why we tag those cells with `skip-execution`.
There are multiple ways to edit cell metadata in the Jupyter interface.
One of the most convenient ways is to use the menu “View” > “Cell Toolbar” > “Tags”.

**Attention**: The tag `skip-execution` requires `nbclient>=0.5.5` as per the discussion in [this Jupyter Book issue](https://github.com/executablebooks/jupyter-book/issues/833) and, in particular, [this comment](https://github.com/executablebooks/jupyter-book/issues/833#issuecomment-926173638).