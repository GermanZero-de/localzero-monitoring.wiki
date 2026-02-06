## Software requirements (Linux, WSL)
- Install pyenv, Python 3.11, pip, pipx, poetry (v2+), pre-commit (or via brew instead of apt):
```bash
sudo apt update
sudo apt install python3.11 python-is-python3 python3-venv python3-pip pipx
pipx ensurepath
pipx install poetry
pip install pre-commit
```
- If using ZSH, add [poetry-env plugin](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/poetry-env) to automatically activate the environment
- Or use [direnv](https://direnv.net/) to automatically load the .envrc
- [Install Yarn version 3](https://yarnpkg.com/getting-started/install)
- [Install node.js](https://nodejs.org/en/download)
- Install [Docker Desktop](https://www.docker.com/) or [Docker Engine and Docker Compose without Docker Desktop](https://docs.docker.com/engine/install/), if you prefer and are on Linux/macOS.
- Install npm.

## Install dependencies
```shell
git clone git@github.com:GermanZero-de/localzero-monitoring.git
cd localzero-monitoring
poetry sync
pre-commit install
```

This will
- clone this repository,
- create a python virtual environment using our build tool Poetry,
- install all the dependencies of the project as specified in `pyproject.toml` and `poetry.lock` into this virtual environment, and
- install a pre-commit hook in the cloned repository that will run quality checks on commit.

> [!IMPORTANT]
> Whenever you work with the project, call `eval $(poetry env activate)` first (zsh's poetry-env plugin will do this for you automatically)!

Whenever the dependencies change, call `poetry sync` first.

### Tips for vscode

After cloning the repository, open the new directory with vscode.
Recommended extensions should be offered. If not, go to the "Extensions" side-bar and enter `@recommended`. Then select "Install Workspace Recommended Extensions".

## Next steps

See [How to start the development server](How-to-start-the-development-server).