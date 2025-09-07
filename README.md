# dotfiles

Dotfiles

### Installation

> [!WARNING]
> You need to have Homebrew installed before running this.


```shell
brew install dotbot
```

```shell
git clone https://github.com/chriskacerguis-avum/dotfiles.git ~/.dotfiles
```

```shell
dotbot -d ~/.dotfiles -c ~/.dotfiles/install.conf.yaml 
```

## Finish up

Do not edit the .files, they all get overwritten.  Use a `.local` version (e.g. `.zshenv.local`)


You should do the following

- Create a `~/.gitconfig.local`

```shell
[user]
	name = FirstName LastName
	email = YourEmailAddress@domain.com
```