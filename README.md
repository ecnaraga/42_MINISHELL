# 🐚 Minishell — A bash-like shell in C

A UNIX shell written from scratch in C, reproducing the core behavior of bash: command parsing, pipes, redirections, environment variables, signals and built-in commands.
42 Paris common core project — **graded 125/125** (mandatory + bonus).

---

## 🎯 Goals

- **Parsing**: tokenize and parse the command line, with single and double quotes and syntax error detection
- **Execution**: find and run programs through `PATH`, with `fork` / `execve`
- **Pipes**: chain any number of commands (`cmd1 | cmd2 | cmd3`)
- **Redirections**: `<`, `>`, `>>` and heredoc `<<`
- **Environment variables**: expansion of `$VAR` and `$?` (exit status of the last command)
- **Signals**: `Ctrl-C`, `Ctrl-D` and `Ctrl-\` behave like in bash
- **Built-ins**: `echo -n`, `cd`, `pwd`, `export`, `unset`, `env`, `exit`
- **Bonus**: `&&` and `||` operators with parentheses for priorities, `*` wildcards in the current directory

---

## 🛠️ Tech stack

| Area | Technologies |
|---|---|
| Language | C, following the 42 Norm (no `for`, no `switch`, no global variables except for signals, functions under 25 lines) |
| System calls | `fork`, `execve`, `pipe`, `dup2`, `waitpid`, `sigaction`, `opendir` / `readdir` |
| Libraries | GNU Readline (prompt and history), our own C library (`libft`) |
| Memory | custom memory manager to track and free every allocation, no leaks (checked with Valgrind) |

**Project structure**

```
srcs/
├── parsing/       # tokenizer and syntax checks
├── expand/        # $VAR and $? expansion, quote removal
├── parenthesis/   # && / || operators and priorities
├── wildcards/     # * expansion
├── redir/ heredoc/
├── pipex/ exec/   # pipes, fork / execve
├── builtin/       # echo, cd, pwd, export, unset, env, exit
├── signal/
└── garbagge/      # memory manager
```

---

## 🚀 How to run it

**Prerequisites:** Linux or macOS, `cc`, `make` and the GNU Readline library.
```bash
sudo apt install libreadline-dev   # Debian / Ubuntu
```

1. **Clone and compile**
   ```bash
   git clone https://github.com/ecnaraga/42_MINISHELL.git
   cd 42_MINISHELL
   make
   ```

2. **Launch the shell**
   ```bash
   ./minishell
   ```

3. **Try a few commands**
   ```bash
   ls -la | grep src | wc -l
   cat << EOF > out.txt
   echo "Hello $USER" && (false || echo "fallback")
   ls *.c
   ```

You can also run it non-interactively:
```bash
echo "echo hello | tr a-z A-Z" | ./minishell
```