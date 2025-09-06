## PHP

### Function, class and variable nomenclature

- Functions and variables are to be specified in camelCase
- Classes are to be specified in PascalCase
- Constants and to be specified in all capital letters
- Routes are to be defined in lowercase with different functionalities separated by "/" as in "controller/functionality", eg. "item/add"


### Spacing and identantion

The project will use Laravel Pint as an automatic code styler for PHP code. Laravel Pint will ensure there is proper spacing and identation. To execute laravel Pint run:

```
./vendor/bin/pint
```
If Pint has not been downloaded, run:

```
composer require laravel/pint --dev
```

Laravel Pint uses standard PSR-12 for style in PHP. If formatting is carried out manually, refer to the  [PSR-12 guide](https://www.php-fig.org/psr/psr-12/).

## HTML & CSS

We will use [Google's HTML/CSS Style Guide](https://google.github.io/styleguide/htmlcssguide.html) for formatting raw HTML and CSS files. However, we will not use raw HTML and CSS, as most files will have Blade templating as well as HTML.

### Summary
- Two space identation (not tabs)
- No trailing whitespace
- Break lines at 80 characters
- Lowercase HTML code
- No mixing HTML, CSS, JavaScript

## JavaScript

For any JavaScript code used in the project, stick to the same naming conventions as in PHP. For formatting functions, loops and control structures, refer to the following [W3 School´s Guide](https://www.w3schools.com/js/js_conventions.asp).


## Blade 

We will use [Blade](https://laravel.com/docs/12.x/blade) for templating wherever possible. Utilize existing templates, child templates and maintain consistency between views and templates used. Refer to the following [guide](https://w3schools.tech/tutorial/laravel/laravel_blade_templates) for more information.



## References
- https://www.php-fig.org/psr/psr-12/
- https://google.github.io/styleguide/htmlcssguide.html
- https://www.freecodecamp.org/news/snake-case-vs-camel-case-vs-pascal-case-vs-kebab-case-whats-the-difference/
- https://laravel.com/docs/12.x/blade
- https://w3schools.tech/tutorial/laravel/laravel_blade_templates
- https://www.w3schools.com/js/js_conventions.asp
