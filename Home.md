- [Start](#start)
  * [How it works?](#how-it-works)
    + [Simple answer](#simple-answer)
    + [Detailed workflow with code](#detailed-workflow-with-code)
  * [How to set `/home/user` as home instead of `/home/user/.xxh`?](#how-to-set---home-user--as-home-instead-of---home-user-xxh)
  * [What about speed?](#what-about-speed)
  * [What is seamless mode?](#what-is-seamless-mode)
- [Packages for xxh](#packages-for-xxh)
  * [How I can install xxh packages (shells or plugins)?](#how-i-can-install-xxh-packages--shells-or-plugins)
  * [What is xxh plugin?](#what-is-xxh-plugin)
  * [What is xxh prerun plugin?](#what-is-xxh-prerun-plugin)
  * [How to change `pluginrc` run order to run some plugin before others?](#how-to-change--pluginrc--run-order-to-run-some-plugin-before-others)
- [Advanced questions](#advanced-questions)
  * [What if my `host_internal` can be reached only from my `host_external`?](#what-if-my--host-internal--can-be-reached-only-from-my--host-external)
  * [How to add environment variables list?](#how-to-add-environment-variables-list)
- [Development and contribution](#development-and-contribution)
  * [What is the easiest way to debug shell and plugins?](#what-is-the-easiest-way-to-debug-shell-and-plugins)
- [I have a new question!](#i-have-a-new-question)

## Start
### How it works?
#### Simple answer
When you run `xxh myhost` command xxh download portable shell and store locally to future use. Then if it needed xxh upload the portable shell, init scripts and plugins to the host. Finally xxh make ssh connection to the host and run portable shell without any system installs, root access and affection on the target host.

#### Detailed workflow with code
When you run `xxh myhost +s zsh`:

1. The repo https://github.com/xxh/xxh-shell-zsh will be cloned to `~/.xxh/shells/xxh-shell-zsh` directory and the portable zsh shell will be built in the `~/.xxh/shells/xxh-shell-zsh/build` directory. Then xxh upload the `build` directory to `myhost:~/.xxh`.
2. In the `build` directory [there is `entrypoint.sh`](https://github.com/xxh/xxh-shell-zsh/blob/def291e8258415477370af17556197e763546579/entrypoint.sh#L1) which is [the start script for xxh shell](https://github.com/xxh/xxh/blob/0.7.9/xxh_xxh/xxh.py#L962).
4. The `entrypoint.sh` [load xxh prerun plugins written on bash](https://github.com/xxh/xxh-shell-zsh/blob/def291e8258415477370af17556197e763546579/entrypoint.sh#L125-L133). Prerun plugins common used to load configs for third party tools and indifferent to the xxh shell.
5. Then `entrypoint.sh` run xxh shell (zsh in this case) [using `zshrc` file as initialization script](https://github.com/xxh/xxh-shell-zsh/blob/b1e2e7fbb958e95ac21e9bd53c958a25154044cc/zshrc#L1).
6. The `zshrc` script [loads the xxh plugins for zsh](https://github.com/xxh/xxh-shell-zsh/blob/b1e2e7fbb958e95ac21e9bd53c958a25154044cc/zshrc#L8-L36).
7. By default `$HOME` will be `~/.xxh` directory to follow the hermetic idea and encourage the tools save the configs and cache in this directory. 
8. As result you'll be on the host in Zsh shell with loaded plugins without root access, installations and affection on the host.

### How to set `/home/user` as home instead of `/home/user/.xxh`? 

Add `+hhh '~'` argument to the command or to `config.xxhc`. 

By default xxh uses hermetic environment where `$HOME` is `/home/user/.xxh`. When you add `+hhh '~'` argument 
you set `$HOME` to your ordinary user home directory on host. Note that [XDG](https://specifications.freedesktop.org/basedir-spec/basedir-spec-latest.html) 
directories are still in `/home/user/.xxh`. This is semihermetic because any tools you use during xxh session 
that aren't support XDG can write to your home directory. 

Finally when you don't need hermetization and you want to use xxh like ssh just add two arguments:  `+hhh '~' +hhx '~'`.
By this way you set the [XDG](https://specifications.freedesktop.org/basedir-spec/basedir-spec-latest.html) 
directories to user home and any tools you use during ssh and xxh will have the same data, configs and cache. 

### What about speed?

The first connection takes time for downloading, building and uploading portable shell. It depends on portable shell size and channel speed. But when xxh is installed on the host and you do just `xxh myhost` then it works as ordinary ssh connection speed plus speed of initializing the shell you used. You could monitor all process using `+vv` argument.

### What is seamless mode?

When you run `source xxh.**** myhost` the script get the environment variables and 
bring it to the xxh session. For example if you are in Oh My Zsh with `agnoster` theme with `(git docker ubuntu)` 
plugins then command `xxh +I xxh-plugin-zsh-ohmyzsh && source xxh.zsh myhost` brings you to `myhost` with appropriate theme and plugins.

Watch [seamless mode demo for zsh](https://asciinema.org/a/rCiT9hXQ5IdwqOwg6rifyFZzb).

To use [seamless mode](https://github.com/xxh/xxh/wiki#what-is-seamless-mode) on xxh AppImage run `mv xxh.AppImage xxh && ./xxh ++extract-sourcing-files` to extract `xxh.*sh` files to the current directory then run `source xxh.zsh myhost` command for seamless connecting.

### What is config file?

To reusing arguments there is `~/.config/xxh/config.xxhc` config file in [YAML](https://en.wikipedia.org/wiki/YAML) format. The path to the config could be modified by `+xc` argument.

Example:
```yaml
hosts:
  ".*":                       # for all hosts
    +s: fish                    # use Fish shell

  myhost:                     # settings for myhost
    -p: 2222                    # set special port
    +s: zsh                     # use zsh shell                         
    +I:                         # install xxh packages (if not installed)
      - xxh-shell-zsh             # install portable Zsh
      - xxh-plugin-zsh-ohmyzsh    # install Oh My Zsh plugin for xxh
    +e:                         # set simple environment variables
      - ZSH_THEME="clean"         # set ohmyzsh theme
      - MYENV="hello world"       # another environment variable
    +hhh: "~"                   # set /home/user as home directory

  "company-.*":               # for all hosts by regex pattern
    +if:                        # don't asking about install
    +s: xonsh-appimage          # use xonsh shell
    +hh: /tmp/.xxh              # use special xxh home directory
    +hhr:                       # remove host xxh home after disconnect
    +I: xxh-plugin-prerun-mc    # midnight commander (mc) config as prerun xxh plugin
```
The arguments will be automatically added when you run `xxh myhost` or `xxh company-server1`. 

## Packages for xxh
### How I can install xxh packages (shells or plugins)?

To install a package from https://github.com/xxh/:
```
xxh +I xxh-shell-example
```

To install from github use just URL:
```shell script
xxh +I https://github.com/xxh/xxh-shell-example
xxh +I https://github.com/xxh/xxh-shell-example/tree/mybranch
```

To install from any git repo use long url `<shell name>+git+<url>`:
```
xxh +I xxh-shell-example+git+https://github.com/xxh/xxh-shell-example
xxh +I xxh-shell-example+git+https://github.com/xxh/xxh-shell-example/tree/mybranch
```
To install from local path use `<shell name>+path+</absolute/path/to/xxh-shell-example>`
```
xxh +I xxh-shell-example+path+/home/user/my-xxh-dev/xxh-shell-example
``` 

### What is xxh plugin? 

It is the set of scripts which will be run on the host when you go using xxh. It could be shell settings, aliases, environment variables, frameworks, extensions, color themes and everything you need. You can find the links to plugins on [xxh-shells repos](https://github.com/search?q=xxh%2Fxxh-shell&type=Repositories). Feel free to fork it.

### What is xxh prerun plugin?
Prerun plugin is a `prerun.sh` bash script. It could be created as separate `xxh-plugin-prerun-<plugin>` or be a part of `xxh-plugin-<shell>-<plugin>`. Prerun plugin script will be load on entrypoint stage before shell running. It can help to bring some config files before running shell and shell plugins. First prerun plugin was created for Midnight Commander - [xxh-plugin-prerun-mc](https://github.com/xxh/xxh-plugin-prerun-mc). It creates presetted `~/.config/mc/ini` file if it is not exists.

### How to change `pluginrc` run order to run some plugin before others?

If xxh-shell support `pluginrc.*` sorting ([zsh example](https://github.com/xxh/xxh-shell-zsh/blob/b1e2e7fbb958e95ac21e9bd53c958a25154044cc/zshrc#L8)) add the prefix with number to the `pluginrc.*` or `prerun.sh` file. For example `090-pluginrc.zsh` will be called before `pluginrc.zsh` but after `010-pluginrc.zsh`. Don't forget make appropriate changes in plugin's `build.sh`.

## Advanced questions

### How to use xxh after xxh to the host?
Install [xxh-plugin-prerun-xxh](https://github.com/xxh/xxh-plugin-prerun-xxh) before connect.

### What if my `host_internal` can be reached only from my `host_external`?
 
Add `ProxyCommand` or `ProxyJump` to your ssh config [as described](https://superuser.com/questions/96489/an-ssh-tunnel-via-multiple-hops#answer-170592) and then do ordinary `xxh host_internal`.

### How to add environment variables list?

Using arguments:
```
xxh myhost +e VAR_A=1 +e VAR_B=2 +e VAR_C=3
```
Using `~/.config/xxh/config.xxhc`:
```yaml
hosts:
  myhost:
    +e:
      - VAR_A=1
      - VAR_B=2
      - VAR_C=3
```

## Development and contribution

### What is the easiest way to debug shell and plugins?
Clone the repos, modify and use `+RI` argument with `path` in xxh command:
```
mkdir /tmp/xxh-dev && cd /tmp/xxh-dev
git clone https://github.com/xxh/xxh-shell-bash-zero
git clone https://github.com/xxh/xxh-plugin-bash-vim
# Modify files in /tmp/xxh-dev and connect with reinstall from path before connect:
xxh myhost +s bash-zero +RI xxh-shell-bash-zero+path+/tmp/xxh-dev/xxh-shell-bash-zero +RI xxh-plugin-bash-vim+path+/tmp/xxh-dev/xxh-plugin-bash-vim
```
Don't forget about verbose mode: `+v` and `+vv` arguments.

If you haven't the host where you can test use [xxh-dev docker containers](https://github.com/xxh/xxh-dev).

### What if I've found [easter egg](https://en.wikipedia.org/wiki/Easter_egg_(media)) in the code?

You're lucky! :)

## I have a new question!
[Ask it here](https://github.com/xxh/xxh/issues/75)