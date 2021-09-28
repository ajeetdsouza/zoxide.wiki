To set an environment variable, you'll want to add a line to your shell configuration file, usually just before calling `zoxide init`. The full list of variables is defined [here](https://github.com/ajeetdsouza/zoxide#environment-variables).

For example, to set a variable `_ZO_ECHO` to `1`:

- **On `bash`:**

  ```bash
  export _ZO_ECHO='1'
  ```

- **On `elvish`:**

  ```elvish
  set E:_ZO_ECHO = '1'
  ```

- **On `fish`:**

  ```fish
  set -x _ZO_ECHO '1'
  ```

- **On `nushell`:**

  ```toml
  [env]
  _ZO_ECHO = "1"
  ```

- **On `powershell`:**

  ```powershell
  $env:_ZO_ECHO = '1'
  ```

- **On `xonsh`:**

  ```xonsh
  $_ZO_ECHO = '1'
  ```

- **On `zsh`:**

  ```zsh
  export _ZO_ECHO='1'
  ```

- On any other POSIX shell:

  ```shell
  export _ZO_ECHO='1'
  ```