# Hi there 👋

[![Test](https://github.com/ruka-lang/ruka/actions/workflows/test.yml/badge.svg?event=pull_request)](https://github.com/ruka-lang/ruka/actions/workflows/test.yml) |
[![License: APACHE](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0) |
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

# Brief Overview

`Ruka` is a programming language with a focus on simplicity and ease of use while still providing type safety and performance. Compiled, statically typed, garbage collected.

# Installation

Ruka is released for macOS on Apple silicon. This installs `rukaup`, the toolchain manager, which then installs the newest toolchain:

```sh
curl -fsSL https://raw.githubusercontent.com/ruka-lang/ruka/main/install.sh | sh
```

Everything goes under `~/.ruka`, or the folder `RUKA_HOME` names. The installer prints the line that puts `ruka` on your `PATH`.

| Command | Does |
| --- | --- |
| `rukaup install [version]` | installs a version, or the newest |
| `rukaup update` | installs the newest version and uses it |
| `rukaup default <version>` | makes an installed version the one in use |
| `rukaup list` | shows the installed versions |
| `rukaup remove <version>` | removes an installed version |

To take Ruka off a machine, delete `~/.ruka` and the `PATH` line.

To build from source instead, clone the repository and run `scripts/build.sh`, which writes `bin/ruka`.

# Documentation

- [Read the docs](https://www.ruka-lang.org)
- [Language Reference](https://www.ruka-lang.org/reference) — Full reference covering all language features with examples
- [Language Grammar](https://www.ruka-lang.org/grammar) — EBNF formal grammar describing Ruka syntax

# License

`Ruka` is distributed under the terms of both the MIT license and the Apache License (Version 2.0). See license-apache and license-mit for details

[Read the docs](https://www.ruka-lang.org)

## Important Repositories
- [Toolchain](https://www.github.com/ruka-lang/ruka)
- [Neovim Plugin](https://www.github.com/ruka-lang/ruka.nvim)
- [Zed Extension](https://www.github.com/ruka-lang/zed-ruka)

<!--

**Here are some ideas to get you started:**

🙋‍♀️ A short introduction - what is your organization all about?
🌈 Contribution guidelines - how can the community get involved?
👩‍💻 Useful resources - where can the community find your docs? Is there anything else the community should know?
🍿 Fun facts - what does your team eat for breakfast?
🧙 Remember, you can do mighty things with the power of [Markdown](https://docs.github.com/github/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
-->
