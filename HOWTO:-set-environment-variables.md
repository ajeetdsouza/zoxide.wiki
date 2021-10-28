The examples below assume you want to set the `ZO_ECHO` variable to 1. The full list of variables can be found [here](https://github.com/ajeetdsouza/zoxide#environment-variables).

The way you set environment variables is dependent on your shell:

<details>
<summary>bash</summary>

Add this to your configuration (usually `~/.bashrc`):

```sh
export _ZO_ECHO='1'
```

</details>

<details>
<summary>elvish</summary>

Add this to your configuration (usually `~/.elvish/rc.elv`):

```sh
set E:_ZO_ECHO = '1'
```

</details>

<details>
<summary>fish</summary>

Add this to your configuration (usually `~/.config/fish/config.fish`):

```fish
set -x _ZO_ECHO '1'
```

</details>

<details>
<summary>nushell</summary>

Add this to your configuration (find it by running `config path` in Nushell):

```toml
[env]
_ZO_ECHO = "1"
```

</details>

<details>
<summary>powershell</summary>

Add this to your configuration (find it by running `echo $profile` in
PowerShell):

```powershell
$env:_ZO_ECHO = '1'
```

</details>

<details>
<summary>xonsh</summary>

Add this to your configuration (usually `~/.xonshrc`):

```python
$_ZO_ECHO = '1'
```

</details>

<details>
<summary>zsh</summary>

Add this to your configuration (usually `~/.zshrc`):

```sh
export _ZO_ECHO='1'
```

</details>

<details>
<summary>any POSIX shell</summary>

Add this to your configuration:

```sh
export _ZO_ECHO='1'
```

</details>