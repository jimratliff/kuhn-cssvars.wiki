# Overview
In general, all the action will take place in the `sass` directory. In this particular theme, the definitions of Sass variables were in "partial" files (see [Sass Basics](https://sass-lang.com/guide)) in the `variables-site` subdirectory of `sass`; i.e., the directory of interest is:
```
wp-content/themes/kuhn-cssvars/sass/variables-site
```
1. Create a new partial file to hold the new CSS variable definitions: `variables-site/_custom-properties.scss`.
1. Add `@import "custom-properties";` as the first line of `variables-site/_variables-site.scss`. (This partial with the same name as its directory contains only `@import` commands to govern the loading of the Sass files in that directory.)
1. Refactor the existing Sass-variable code in `variables-site/_colors.scss`
1. Refactor the existing Sass-variable code in `variables-site/_typography.scss`
1. Don't try to refactor the existing Sass-variable code in `variables-site/_structure.scss`, because the interesting Sass variables are used to specify breakpoints in `@media` queries. CSS variables cannot be used for this purpose. (See "Limitations" under [README.md](https://github.com/jimratliff/kuhn-cssvars/blob/master/README.md).)

# The new CSS variables
`wp-content/themes/kuhn-cssvars/sass/variables-site/_custom-properties.scss`

***

```/*	New partial, specific to the Kuhn-CSSvars fork, to hold the new CSS variables  */
:root {
/***	Refactors partial _colors.scss ****/
/*	Specific colors */
	--color-grey-black:		hsl(210, 10%, 15%)	;
	--color-grey-dark:		hsl(210, 10%, 27%)	;
	--color-grey-light:		hsl(0, 0%, 80%)		;
	--color-grey-x-light:	        hsl(0, 0%, 95%)		;
/*	Background color assignments */
	--color-background-body:		#fff	;
	--color-background-screen:		#f1f1f1	;
	--color-background-hr:			#ccc	;
	--color-background-button:		#e6e6e6	;
	--color-background-pre:			#eee	;
	--color-background-ins:			#fff9c0	;
/*	Text color assignments */
	--color-text-screen:			#21759b	;
	--color-text-input:			#666	;
	--color-text-input-focus:		#111	;
/*	Border color assignments */
	--color-border-button:			#ccc #ccc #bbb	;
	--color-border-button-hover:	        #ccc #bbb #aaa	;
	--color-border-button-focus:	        #aaa #bbb #bbb	;
	--color-border-input:			#ccc			;
	--color-border-abbr:			#666			;
/*	Link color assignments */
	--color-link:			var(--color-grey-black);
	--color-link-visited:	        var(--color-grey-dark);
	--color-link-hover:		var(--color-grey-black);
	--color-text-main:		var(--color-grey-black);
/***	Refactors partial _typography.scss ****/
	--font-main:				'Rubik', sans-serif			;
	--font-meta:				'Roboto Mono', sans-serif	;
	--font-code:				Monaco, Consolas, "Andale Mono", "DejaVu Sans Mono", monospace	;
	--font-pre:				"Courier 10 Pitch", Courier, monospace							;
	--font-line-height-body:	1.5	;
	--font-line-height-pre:		1.6	;
}
```
# Refactoring `_colors.scss`
The old, replaced code is commented out, making the changes obvious.

`/wp-content/themes/kuhn-cssvars/sass/variables-site/_colors.scss`

***
```
/*
$color__grey_black: hsl(210, 10%, 15%);
$color__grey_dark: hsl(210, 10%, 27%);
$color__grey_light: hsl(0, 0%, 80%);
$color__grey_x_light: hsl(0, 0%, 95%);
*/

$color__grey_black:		var(--color-grey-black)	;
$color__grey_dark:		var(--color-grey-dark)	;
$color__grey_light:		var(--color-grey-light)	;
$color__grey_x_light:	        var(--color-grey-x-light)	;

/*
$color__background-body: #fff;
$color__background-screen: #f1f1f1;
$color__background-hr: #ccc;
$color__background-button: #e6e6e6;
$color__background-pre: #eee;
$color__background-ins: #fff9c0;
*/

$color__background-body:	var(--color-background-body)	;
$color__background-screen:	var(--color-background-screen)	;
$color__background-hr:		var(--color-background-hr)	;
$color__background-button:	var(--color-background-button)	;
$color__background-pre:		var(--color-background-pre)	;
$color__background-ins:		var(--color-background-ins)	;

/*
$color__text-screen: #21759b;
$color__text-input: #666;
$color__text-input-focus: #111;
*/

$color__text-screen:		var(--color-text-screen)	;
$color__text-input:		var(--color-text-input)	        ;
$color__text-input-focus:	var(--color-text-input-focus)	;

/*
$color__link: $color__grey_black;
$color__link-visited: $color__grey_dark;
$color__link-hover: $color__grey_black;
$color__text-main: $color__grey_black;
*/

$color__link:			var(--color-link)			;
$color__link-visited:	        var(--color-link-visited)	;
$color__link-hover:		var(--color-link-hover)		;
$color__text-main:		var(--color-text-main)		;

/*
$color__border-button: #ccc #ccc #bbb;
$color__border-button-hover: #ccc #bbb #aaa;
$color__border-button-focus: #aaa #bbb #bbb;
$color__border-input: #ccc;
$color__border-abbr: #666;
*/

$color__border-button:			var(--color-border-button)	;
$color__border-button-hover:	        var(--color-border-button-hover);
$color__border-button-focus:	        var(--color-border-button-focus);
$color__border-input:			var(--color-border-input)	;
$color__border-abbr:			var(--color-border-abbr)	;
```
# Refactoring `_typography.scss`
The old, replaced code is commented out, making the changes obvious.

`/wp-content/themes/kuhn-cssvars/sass/variables-site/_typography.scss`

***
```
/*
$font__main: 'Rubik', sans-serif;
$font__meta: 'Roboto Mono', sans-serif;
$font__code: Monaco, Consolas, "Andale Mono", "DejaVu Sans Mono", monospace;
$font__pre: "Courier 10 Pitch", Courier, monospace;
$font__line-height-body: 1.5;
$font__line-height-pre: 1.6;
*/

$font__main:			var(--font-main)	    ;
$font__meta:			var(--font-meta)	    ;
$font__code:			var(--font-code)	    ;
$font__pre:			var(--font-pre)		    ;
$font__line-height-body:	var(--font-line-height-body);
$font__line-height-pre:		var(--font-line-height-pre) ;
```