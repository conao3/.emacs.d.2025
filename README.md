# .emacs.d.2025

Personal Emacs configuration (`init.el`) maintained by `conao3`. It bootstraps `package.el` with GNU ELPA and MELPA, installs `leaf`, `leaf-keywords`, and `leaf-convert`, and organizes package settings with `leaf`.

## Quick Start

Clone this repository as your Emacs configuration directory and launch Emacs:

```sh
git clone https://github.com/conao3/.emacs.d.2025.git ~/.emacs.d
emacs
```

On first launch, `init.el` refreshes package archives and installs `leaf`, `leaf-keywords`, and `leaf-convert` automatically before evaluating the remaining declarations.

## Structure

`init.el` follows a single-file declarative layout:

1. **Package archives**: configures `package-archives` with GNU ELPA and MELPA, then initializes `package.el`.
2. **Bootstrap**: ensures `leaf`, `leaf-keywords`, and `leaf-convert` are installed and runs `(leaf-keywords-init)`.
3. **Declarations**: defines roughly 33 `leaf` blocks covering built-in Emacs defaults and third-party packages.

Example bootstrap pattern used in `init.el`:

```emacs-lisp
(eval-and-compile
  (require 'package)
  (add-to-list 'package-archives '("melpa" . "https://melpa.org/packages/") t)
  (package-initialize)
  (unless (package-installed-p 'leaf)
    (package-refresh-contents)
    (package-install 'leaf))
  (leaf leaf-keywords
    :ensure t
    :config
    (leaf-keywords-init))
  (leaf leaf-convert :ensure t))
```

## License

`init.el` is licensed under the GNU General Public License v3.0 (GPL-3.0), as stated in its file header.
