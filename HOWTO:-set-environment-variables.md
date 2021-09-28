To set an environment variable, you'll want to add a line to your shell configuration file, usually just before you [initialize `zoxide`](https://github.com/ajeetdsouza/zoxide#step-2-add-zoxide-to-your-shell). The full list of variables can be found [here](https://github.com/ajeetdsouza/zoxide#environment-variables).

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