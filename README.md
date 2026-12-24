# ft_ls

My own implementation of the Unix **`ls`** command in C. Project at 42 School.

## Supported options

| Option | Description |
|---|---|
| `-l` | Long listing format (permissions, links, owner, group, size, date) |
| `-a` | Include hidden files |
| `-R` | List subdirectories recursively |
| `-r` | Reverse sort order |
| `-t` | Sort by modification time |
| `-S` | Sort by file size |

Options can be combined, e.g. `./ft_ls -laRt`.

## Installation

```sh
git clone https://github.com/jsauron/LS.git
cd LS
make
```

## Usage

```sh
./ft_ls -la /tmp
```

## License

[MIT](LICENSE)

<p align="center"><a href="https://github.com/jsauron">Made with 🤍 by Jeanne Sauron</a></p>
