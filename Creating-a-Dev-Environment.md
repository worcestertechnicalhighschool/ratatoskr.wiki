# Prerequisites

## VSCode Extensions

- [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python) (because python)
- [Django](https://marketplace.visualstudio.com/items?itemName=batisteo.vscode-django) (django template syntax highlighting)
- [GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens) (very good extension in general, everyone should have it)

## Tools

- [Visual Studio Code](https://aka.ms/vscode) (recommended code editor, but if you are truly insane you can use [vim](https://github.com/vim/vim) lmao)
- [pipenv](https://pypi.org/project/pipenv/) (virtual environments)
- [git](https://git-scm.com/) (version control)
- [GitHub CLI](https://cli.github.com/) (github authorization)

## Things to do before setting up

- Make sure you are logged in to GitHub via GitHub CLI. To do this, run `gh auth login` in a terminal and follow the steps.

## Tips

- You can open a PowerShell terminal in a directory by pressing <kbd>shift</kbd>+<kbd>right-click</kbd> and selecting "Open in Powershell terminal" in the right click prompt. This option is not shown when right clicking normally.
- In VSCode, to open an integrated terminal you can press <kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>`</kbd>.

# Setting up a Dev Environment

## Step 1: Clone the repo

- Open up a terminal then navigate to your preferred directory
- Run `git clone https://github.com/worcestertechnicalhighschool/ratatoskr.git`
- Run `cd ./ratatoskr`
- Run `code .` to open VSCode in the current directory

## Step 2: Setup a virtual environment

- In a terminal, run `pipenv install`
- That's it I guess...

