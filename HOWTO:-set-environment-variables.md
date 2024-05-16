The way you set environment variables is dependent on your shell. Assuming you want to set the `_ZO_ECHO` variable to `1`:

<details>
<summary><b>Bash</b></summary>

<blockquote>

Add this to your configuration (usually `~/.bashrc`):

```sh
export _ZO_ECHO='1'
```

</blockquote>
</details>

<details>
<summary><b>cmd.exe (with Clink)</b></summary>

<blockquote>

Add this to your configuration (find it by running `clink info` in cmd.exe):

```batchfile
set _ZO_ECHO=1
```

</blockquote>
</details>

<details>
<summary><b>Elvish</b></summary>

<blockquote>

Add this to your configuration (usually `~/.elvish/rc.elv`):

```sh
set E:_ZO_ECHO = '1'
```

</blockquote>
</details>

<details>
<summary><b>Fish</b></summary>

<blockquote>

Add this to your configuration (usually `~/.config/fish/config.fish`):

```fish
set -x _ZO_ECHO '1'
```

</blockquote>
</details>

<details>
<summary><b>Nushell</b></summary>

<blockquote>

Add this to your configuration (find it by running `config path` in Nushell):

```toml
[env]
_ZO_ECHO = "1"
```

</blockquote>
</details>

<details>
<summary><b>PowerShell</b></summary>

<blockquote>

Add this to your configuration (find it by running `echo $profile` in
PowerShell):

```powershell
$env:_ZO_ECHO = '1'
```

</blockquote>
</details>

<details>
<summary><b>Xonsh</b></summary>

<blockquote>

Add this to your configuration (usually `~/.xonshrc`):

```python
$_ZO_ECHO = '1'
```

</blockquote>
</details>

<details>
<summary><b>Zsh</b></summary>

<blockquote>

Add this to your configuration (usually `~/.zshrc`):

```sh
export _ZO_ECHO='1'
```

</blockquote>
</details>

<details>
<summary><b>Any POSIX shell</b></summary>

<blockquote>

Add this to your configuration:

```sh
export _ZO_ECHO='1'
```

</blockquote>
</details>

> [!NOTE]
> These must be set before calling `zoxide init`. The full list of configurable variables can be found [here](https://github.com/ajeetdsouza/zoxide#environment-variables).