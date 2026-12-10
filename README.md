## FireSourcery

Embedded motor control, the host tools that talk to it, and a modular Obsidian vault kept with Claude Code.

| Project                                                                                     | What it is                                                                                                                           | Language         | License      |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ | ---------------- | ------------ |
| [**Modular Vault**](https://github.com/FireSourcery/modular-vault)<br><sub>the latest</sub> | An Obsidian vault that Claude Code helps keep: an LLM wiki, one git repository per module, and typed object notes                    | Markdown, Python | MIT          |
| [**FireSourcery Library**](https://github.com/FireSourcery/FireSourcery_Library)            | Embedded C library with a field-oriented motor control stack for bare-metal Cortex-M0+ and M4                                        | C                | GPL-3.0      |
| [**cmdr**](https://github.com/FireSourcery/cmdr_repo)                                       | Dart and Flutter packages for embedded-systems GUIs: widgets, connections, settings, and `struct_data` for binary structs and codecs | Dart             | BSD-3-Clause |
| [**ASSMedia**](https://github.com/FireSourcery/ASSMedia)                                    | Anti-Social Social Media: your X bookmarks and Instagram saves, downloaded and filed as pages in your Obsidian vault                 | Python           | Unlicense    Vault

**One Obsidian vault, many git repositories.** A shared core, *Meta*, holds the rules Claude follows, the templates, classes and Bases those rules name, the wiki tools, and two Claude Code plugins. Every vault clones it. Each **module** (a domain's wiki, a team's wiki, your own records) is a repository of its own, so it can be cloned onto another machine, shared with a team, or mapped into a code project, and nothing personal travels with it.

| Feature | What it gives you |
|---|---|
| **LLM wiki** | Claude compiles the sources you drop into `raw/` into a linked wiki: a page per source, concept and named thing, with footnote citations and a one-line description each. Built on Andrej Karpathy's [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) |
| **Modular vault** | One repository per module, each with its own history and origin. Your personal records get a module with a private origin |
| **Object notes** | Typed records such as a person, a meeting or a project. Each type is a template, a Fileclass class and a Base, paired by name |

<p align="center"><a href="https://firesourcery.github.io/FireSourcery/">firesourcery.github.io/FireSourcery</a></p>
