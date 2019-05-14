The following code is provided as a test showing that you can indeed change the formatting of a WordPress website by specifying values for the new CSS variables.

The below code can be entered in Dashboard » Appearance » Customize » Additional CSS (or any of many [plugins for the entry of custom CSS](https://wordpress.org/plugins/search/%22custom+css%22/)).

Note: "Additional CSS," as well as many custom-CSS plugins, do not understand (at least as of May 2019) that CSS variables are valid CSS, and they flag them as errors (e.g., `Expected RBRACE`). However, you can typically override their complaints. (E.g., in "Additional CSS" you will see a checkbox "Update anyway, even though it might break your site?")
```
:root{
	--color-link: blue;
	--color-link-hover: red;
	--color-background-body: orange;
	--font-main: serif;
	--font-meta: cursive;
	--color-text-main: green;
}
```
The above code will result in the following changes:

On the front page:
- "Hello World!" appears in a serif font (rather than the default sans-serif Rubik).
- The post-meta line (e.g., "Published May 13, 2019") appears in a cursive font (rather than the default Roboto Mono font)
- The body text appears in green.
- The body background (e.g., of a post, but not of the front page) is orange.