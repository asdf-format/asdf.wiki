# Writing Mkdocs

This page is intended as a guide to writing Mkdocs documentation for developers familiar with Sphinx.

## Navigation

We use the [literate-nav](https://oprypin.github.io/mkdocs-literate-nav/) plugin, which defines site navigation in the root `SUMMARY.md` file using a list of standard markdown links.

Subdirectories can have their navigation defined via the root `SUMMARY.md` (using indented sublists), or they can contain their own navigation file. Child navigation files can be recursively included in the root file by using a link ending in a slash, e.g. `* [My Folder](my-folder/)`.

## API Docs

The [mkdocstrings](https://mkdocstrings.github.io/) and [mkdocstrings-python](https://mkdocstrings.github.io/python/) plugins provide the equivalent functionality of Sphinx's `autodoc` by generating API documentation for specified Python modules and objects.

We use the [api-autonav](https://github.com/tlambert03/mkdocs-api-autonav) plugin to automatically generate pages for each Python module and make calls to mkdocstrings as needed. This is the equivalent of Sphinx's `autosummary` or `automodapi`.

## Writing Documentation

Mkdocs supports all features of [standard markdown](https://daringfireball.net/projects/markdown/), as well as many additional features via mkdocs plugins, markdown extensions, and theme features.
This guide assumes basic familiarity with markdown. Below I've highlighted some additional features that are specific to mkdocs.

### Links

Mkdocs supports standard markdown links of the form `[Link Text](link_target.md)`.
Relative links are resolved relative to the current page. Absolute links are resolved relative to the `docs/` directory.

### Autorefs

Mkdocs also supports automatic references via the [autorefs](https://mkdocstrings.github.io/autorefs/) plugin.

Autorefs can be used to reference API objects using the syntax `[Link Text][path.to.Object]`.
If the link text is itself a valid object then the target can be omitted, e.g. `[asdf.open][]`, ``[`asdf.open`][]``, and ``[`asdf.open()`][]`` are all valid references.

Autorefs can also link to arbitrary headers within other pages. This can be done via the header's auto-generated slug, so this section could be referenced using `[This Section][autorefs]`.
However, as we add pages these auto-generated slugs will become ambiguous very quickly. The better option is to add markdown anchors of the form `[](){ #id-of-the-anchor }`.

With anchors, the section header would become:

```md
[](){ #writing-mkdocs-autorefs }
### Autorefs
```

I can then reference the anchor as `[This Section][writing-mkdocs-autorefs]`.

#### Intersphinx References

Like Sphinx, Mkdocs supports references to other projects via `intersphinx` inventories. Inventories are loaded by the `mkdocstrings-python` plugin and specified in `properdocs.yml`, and can be referenced using autoref syntax like any other identifier.
By default, only Python objects are loaded from the inventory. However, generic Sphinx references can also be loaded by specifying `domains: ["std", "py"]` in the config.

### Admonitions

Admonitions in mkdocs work similarly to Sphinx:

```md
!!! note
    This is a note admonition

!!! warning
    This is a warning admonition

??? note
    This is a collapsible note admonition
```

### Code Blocks

Mkdocs uses standard markdown fenced code blocks surrounded by backticks:

    ```python
    print("Hello World")
    ```

You can also use an indented block, although without the ability to specify the language.

You can optionally enable line numbers for a code block using `linenums="<start>"`, e.g.:

    ```py linenums="1"
    ```



#### Pycon Blocks

For doctest to work properly `pycon` blocks need to have a final output line, otherwise it will assume the trailing backticks are part of the block. That means that you will need to add a trailing newline if the last executed line produces no output.

    # Okay (final output line)
    ```pycon
    >>> x = 2
    >>> print(x)
    2
    ```

    # Doctest will fail
    ```pycon
    >>> x = 2
    ```

    # Okay (trailing newline)
    ```pycon
    >>> x = 2
    
    ```

The trailing newline is not shown in the rendered output.

### Snippets

In the same way that Sphinx uses the `.. include::` RST directive, we can insert parts of other files into the current file using the markdown [Snippets](https://facelessuser.github.io/pymdown-extensions/extensions/snippets/) extension.

In the simplest form, you can insert the entire contents of a file using `--8<-- "<FILENAME>"`, e.g.

```md
# Section

--8<-- "myfile.md"

More text
```

You can also insert part of a file by defining *sections* in the target file using `--8<-- [start:<section>]` and `--8<-- [end:section]`. If the target file is markdown you probably want to enclose the section delimiters in comments, e.g.:

```md
<!-- --8<-- [start:mysection] -->
Some Text
<!-- --8<-- [end:mysection] -->
```

And then to reference the section:

```md
--8<-- "myfile.md:mysection"
```

## Extending Mkdocs

### Template Overrides

You can directly modify the HTML templates used by the mkdocs theme (`material` in our case) by adding new template files to `docs/.overrides/`. See the [`mkdocs-material`](https://squidfunk.github.io/mkdocs-material/customization/#extending-the-theme) documentation for details.

### Extra CSS/Scripts

You can include new CSS and JS by adding the files to `docs/assets/` and then specifying them under `extra_css`/`extra_javascript` in `properdocs.yml`.

### Markdown Extensions

Some markdown extensions directly provide ways to extend them with custom functionality, e.g. [Superfences](https://facelessuser.github.io/pymdown-extensions/extensions/superfences/).

You can also create an entirely new markdown plugin and include it in the `plugins` list in `properdocs.yml` (outside the scope of this guide).
This is particularly useful for functionality that will be reused across multiple projects. If the logic will only be needed in the current project, it will probably be easier to create a [mkdocs hook](#mkdocs-hooks).

### Mkdocs Hooks

The primary way to extend mkdocs itself is via its Hooks API.

To do so, simply create a Python file which contains functions that match one or more [mkdocs events](https://properdocs.org/dev-guide/plugins/#events), then add the file to the `hooks` list in `properdocs.yml`.

## Ecosystem

### Mkdocs vs Properdocs vs Zensical

Mkdocs is currently unmaintained. The original developer is apparently working on a Mkdocs 2.0 which is a complete rewrite and will not be backwards compatible.

This document largely uses "Mkdocs" to refer to the documentation system for convenience, but technically we actually use [Properdocs](https://github.com/ProperDocs/properdocs). Properdocs is the maintained fork of mkdocs but is otherwise identical to Mkdocs 1.0.

The likely long-term replacement for Mkdocs is [Zensical](https://zensical.org/), which is developed by the makers of `mkdocs-material` and `mkdocstrings-python`.
Zensical is a completely new codebase but aims to be a drop-in replacement for Mkdocs 1.0.
As of writing it seems to support almost all Mkdocs functionality. All major plugins are either supported or are directly implemented within Zensical.
Currently the only blocker to porting to Zensical is that we use Mkdocs' hooks system, which Zensical does not yet support. Zensical plans to introduce a plugin system in the future, at which point we can probably switch over.