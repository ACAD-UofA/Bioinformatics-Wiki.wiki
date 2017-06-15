In order to provide users with access to a range of software, the ACAD servers provide a number of software _modules_ via [[lmod|http://lmod.readthedocs.io/en/latest/]]. Typically, the user will need to loads a module or modules prior to running an analyses. Please read the [[lmod documentation|http://lmod.readthedocs.io/en/latest/]] for the complete details on how the module system functions. Below is a basic introduction, including a more specific description on how modules are used on the ACAD servers.

# How commands are executed
When you type a command in your `Terminal`, there is some software known as the _shell_ which interprets the command. The default shell on Mac and many Linux systems is `bash`, but other shells behave similarly. A command typed into the shell may refer to either a _shell builtin_ (such as `cd` and `echo`), a shell alias/function, or a standalone program (such as `vim` or `gzip`). The shell first compares your command with its list of builtins, if not found it then compares the command with aliases and functions, and if still not found it looks for standalone programs in your `PATH`. And if no corresponding command is found, an error is reported.

`PATH` is a special _environment variable_ containing a colon separated list of directories. You can look at the value of an environment variable using the `echo` builtin. Note that when referring to environment variables, the variable has a dollar symbol prefix.
<pre>
$ <b>echo $PATH</b>
/usr/local/bin:/bin:/usr/bin:/usr/local/sbin:/usr/sbin:/sbin
</pre>
The above is a standard set of locations for <i>bin</i>ary files on Unix-like systems. The `type` builtin can be used to determine whether a command is a builtin, alias, function, or a standalone program.
<pre>
$ <b>type type</b>
type is a shell builtin
$ <b>type ls</b>
ls is aliased to `ls --color=auto'
$ <b>type vim</b>
vim is /usr/bin/vim
$ <b>type fixworldpoverty</b>
-bash: type: fixworldpoverty: not found
</pre>

Note that when we asked for the `type` of command `vim`, we were told its location.

# The module system modifies your PATH
The `module` command can be used to <i>load</i> or <i>unload</i> or <i>search</i> for available software modules.