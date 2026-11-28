# Neovim Setup Blueprint

## Neovim Setup Prerequisites

### Neovim standard requirements

- sudo pacman -S tree-sitter-cli

### Mason language-server installation requirements
- sudo pacman -S nodejs npm
- *Check the plugin file for lsp.lua file for ls's that cannot be ensure_installed*

### For Molten setup (Jupyter Notebook compatibility for Neovim)
- sudo pacman -S python-pipx
- pipx install jupytext
- *Put in ~/.config/fish/config.fish ⬇️*

```python
set -gx VENV_HOME "$HOME/.virtualenvs"
test -d "$VENV_HOME"; or mkdir -p "$VENV_HOME"

function lsvenv
    ls -1 "$VENV_HOME"
end

function venv
    if test (count $argv) -eq 0
        echo "Please provide venv name"
        return 1
    end
    set -l env_dir "$VENV_HOME/$argv[1]/bin"
    if test -f "$env_dir/activate.fish"
        source "$env_dir/activate.fish"
    else
        source "$env_dir/activate"
    end
end

function mkvenv
    if test (count $argv) -eq 0
        echo "Please provide venv name"
        return 1
    end
    python3 -m venv "$VENV_HOME/$argv[1]"
end

function rmvenv
    if test (count $argv) -eq 0
        echo "Please provide venv name"
        return 1
    end
    if test -d "$VENV_HOME/$argv[1]"
        rm -r "$VENV_HOME/$argv[1]"
    else
        echo "Virtualenv not found: $argv[1]"
        return 1
    end
end
```
- mkvenv neovim
- venv neovim
- pip install pynvim jupyter_client cairosvg plotly kaleido pnglatex pyperclip
- pip install ipykernel
- python -m ipykernel install --user --name project_name

