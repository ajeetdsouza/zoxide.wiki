The way you set environment variables is dependent on your shell. Assuming you want to set the `_ZO_ECHO` variable to `1`:

<details>
<summary>Bash</summary>

Add this to your configuration (usually `~/.bashrc`):

```sh
export _ZO_ECHO='1'
```

</details>

<details>
<summary>Elvish</summary>

Add this to your configuration (usually `~/.elvish/rc.elv`):

```sh
set E:_ZO_ECHO = '1'
```

</details>

<details>
<summary>Fish</summary>

Add this to your configuration (usually `~/.config/fish/config.fish`):

```fish
set -x _ZO_ECHO '1'
```

</details>

<details>
<summary>Nushell</summary>

Add this to your configuration (find it by running `config path` in Nushell):

```toml
[env]
_ZO_ECHO = "1"
```

</details>

<details>
<summary>PowerShell</summary>

Add this to your configuration (find it by running `echo $profile` in
PowerShell):

```powershell
$env:_ZO_ECHO = '1'
```

</details>

<details>
<summary>Xonsh</summary>

Add this to your configuration (usually `~/.xonshrc`):

```python
$_ZO_ECHO = '1'
```

</details>

<details>
<summary>Zsh</summary>

Add this to your configuration (usually `~/.zshrc`):

```sh
export _ZO_ECHO='1'
```

</details>

<details>
<summary>Any POSIX shell</summary>

Add this to your configuration:

```sh
export _ZO_ECHO='1'
```

</details>

Note that these must be set before calling `zoxide init`. The full list of variables can be found [here](https://github.com/ajeetdsouza/zoxide#environment-variables).