- [Configuration | Nushell](https://www.nushell.sh/book/configuration.html)
### Config Env
```text
╭──────────────────────┬─────────────────────────────────────────────────────────╮
│ default-config-dir   │ /home/kawa90/.config/nushell                            │
│ config-path          │ /home/kawa90/.config/nushell/config.nu                  │
│ env-path             │ /home/kawa90/.config/nushell/env.nu                     │
│ history-path         │ /home/kawa90/.config/nushell/history.txt                │
│ loginshell-path      │ /home/kawa90/.config/nushell/login.nu                   │
│ plugin-path          │ /home/kawa90/.config/nushell/plugin.msgpackz            │
│ home-path            │ /home/kawa90                                            │
│ data-dir             │ /home/kawa90/.local/share/nushell                       │
│ cache-dir            │ /home/kawa90/.cache/nushell                             │
│ vendor-autoload-dirs │ [list 5 items]                                          │
│ temp-path            │ /tmp                                                    │
│ pid                  │ 24006                                                   │
│ os-info              │ {record 4 fields}                                       │
│ startup-time         │ 7ms 182µs 323ns                                         │
│ is-interactive       │ true                                                    │
│ is-login             │ false                                                   │
│ history-enabled      │ true                                                    │
│ current-exe          │ /home/linuxbrew/.linuxbrew/Cellar/nushell/0.99.1/bin/nu │
╰──────────────────────┴─────────────────────────────────────────────────────────╯
```
下記が設定ファイルがある場所を示す
```sh
$nu.env-path
```
### Prompt
```sh
# Nushell Environment Config File
#
# version = "0.99.1"

def create_left_prompt [] {
    let dir = match (do --ignore-shell-errors { $env.PWD | path relative-to $nu.home-path }) {
        null => $env.PWD
        '' => '~'
        $relative_pwd => ([~ $relative_pwd] | path join)
    }

    let path_color = (if (is-admin) { ansi red_bold } else { ansi green_bold })
    let separator_color = (if (is-admin) { ansi light_red_bold } else { ansi light_green_bold })
    let path_segment = $"($path_color)($dir)(ansi reset)"

    $path_segment | str replace --all (char path_sep) $"($separator_color)(char path_sep)($path_color)"
}

def create_right_prompt [] {
    # create a right prompt in magenta with green separators and am/pm underlined
    let time_segment = ([
        (ansi reset)
        (ansi magenta)
        (date now | format date '%x %X') # try to respect user's locale
    ] | str join | str replace --regex --all "([/:])" $"(ansi green)${1}(ansi magenta)" |
        str replace --regex --all "([AP]M)" $"(ansi magenta_underline)${1}")

    let last_exit_code = if ($env.LAST_EXIT_CODE != 0) {([
        (ansi rb)
        ($env.LAST_EXIT_CODE)
    ] | str join)
    } else { "" }

    ([$last_exit_code, (char space), $time_segment] | str join)
}
```
