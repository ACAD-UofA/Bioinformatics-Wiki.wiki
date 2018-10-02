```
Linux is a clone of the operating system Unix, written from scratch
by Linus Torvalds with assistance from a loosely-knit team of hackers
across the Net. It aims towards POSIX and Single UNIX Specification
(SUS) compliance.
```

In addition to the low level programming interfaces, `POSIX` and `SUS`
specify a range of applications and their behaviours. Thus any modern
Unix system is superficially similar and each comes with the same
basic set of commands. Any general introduction to Linux or Unix
should serve the same purpose. Notably, MacOSX is a UNIX system,
so a Mac Terminal can be used for practice.

Here is an [[Introduction to Linux|http://www.tldp.org/LDP/intro-linux/html/]], covering most of the basics of using a Linux system.
Beyond the `Absolute basics` (2.2), the most useful sections are about
`Files` (3), `Processes` (4), and `I/O redirection` (5). Further to this,
you will want to learn about [[Editing Files]]. Chapter 6 gives information on using `vi`, an editor that comes with every Unix system. Parts of the
`Networking` section (10) may also be useful.

You may also find the [[Unix philosophy|http://www.faqs.org/docs/artu/ch01s06.html]] to be of interest.

Ok, so now you've skimmed through sections 3, 4 and 5 of the Introduction to Linux. You know about
`man(1)`, `cd(1)`, `ls(1)`, `mv(1)`, `cp(1)`, `rm(1)`, `touch(1)`, `mkdir(1)`,
`rmdir(1)`, `ln(1)`, `df(1)`, `du(1)`, `grep(1)`, `cat(1)`, `more(1)`, `less(1)`,
`head(1)`, `tail(1)`, `ps(1)`, `top(1)`, `kill(1)`, `chmod(1)`, `chown(1)`,
`/usr/bin`, `/usr/sbin`, symbolic links, `$PATH`, `pipe(7)`, `stdin`, `stdout`,
`stderr`, file redirection, and file permissions. You now have most of
the requisite knowledge to start writing shell scripts. These are just
a series of commands that are contained in a file (the script), rather
than typed interactively. Scripts often contain additional *flow control*
statements such as loops (for/while statements) or conditional
execution (if/else statements).

Shell scripts should be limited to tasks that do not require serious
programming effort. If your script is getting long (more than a few
pages), or the flow of execution is not obvious at a glance, then it
is probable that a shell script is not the correct language for the
task. As you should now be aware, there are many different shells to
choose from. All Unix systems come with `/bin/sh` (a Bourne compatible
shell), and I generally recommend writing scripts for this shell, not
others. Anyone caught using `/bin/csh` for scripting should have their
account disabled. Note that ERSA systems are configured in such a way
that makes it difficult to avoid csh.

Even if you don't plan on writing extensive shell scripts, reading up
on how to do so can be of benefit, as anything in a script can be used
interactively at a shell prompt. Three of the most useful commands to
know about when shell scripting are `grep(1)`, `sed(1)` and `awk(1)`. You're
going to use grep a lot. Its worth getting acquainted with its manual
page. Sed and awk are very useful, but its entirely reasonable to be
productive without understanding them properly. I use sed about once a
week, awk every second day, and grep 50 times every day.

[[The Grymoire|http://www.grymoire.com/Unix/index.html]] is an invaluable
resource for shell scripting, despite its many tpyos. It includes tutorials on
bourne shell scripting, regular expressions, grep, awk, and sed. Keep
this as a reference for when you're reading scripts written by other
people!

Some problems are too awkward to solve using a shell script (e.g. you
need some more advanced data structures, mathematical functions, or
plotting facilities). This is the point at which you might consider
learning a fully fledged programming language. I recommend learning
`Python`, because it is easy for beginners to learn and become productive,
while remaining useful for more advanced users. The best way to learn
`Python` is from it's
[[official website|https://docs.python.org/3/tutorial/index.html]].

Note that there are two versions of `Python` that are in widespread use,
2.x and 3.x. It doesn't really matter which version you choose to
learn, there are more similarities than differences. Its probably best
to start with learning Python 3, then once you become familiar with
the language, read about some of the differences between 2 and 3.

Once you start getting the hang of Python, you will need to test
yourself by writing useful programs. Of course, you'll have no end of
real work to do. But if you're looking for a distraction, and an
introduction to some bioinformatics programming, [[http://rosalind.info/]]
provides a set of biological problems which get incrementally more
difficult as you progress. It also has a section for those learning
`Python`. Highly recommended!

Of course, there are many additional packages (aka libraries) for
`Python` that aren't included in the standard Python bundle. It doesn't
make much sense to try to learn any of these without understanding the
basics of Python first. So come back here when you've advanced your
`Python` skills a little. The most useful Python packages are probably
[[NumPy|https://docs.scipy.org/doc/numpy-dev/user/quickstart.html]],
[[SciPy|http://docs.scipy.org/doc/scipy/reference/tutorial/index.html]],
and [[Matplotlib|http://matplotlib.org/users/pyplot_tutorial.html]].
`NumPy` and `SciPy` provide data structures
and functions for fast numerical and statistical computation.
`Matplotlib` is the main plotting package used by Python programmers,
which works seamlessly with native `Python`, or `NumPy`, data structures.
Unfortunately, the documentation for `NumPy`, `SciPy` and `Matplotlib` can
be somewhat confusing if you want to do something outside the remit of
the tutorials. The reference documentation is still better than R's
documentation, but you'll probably be more comfortable searching google and
looking on stackoverflow when you get stuck.

Two other `Python` packages that may be of use are
[[Pandas|http://pandas.pydata.org/pandas-docs/stable/tutorials.html]] and
[[BioPython|http://biopython.org/wiki/Documentation]].
I do not use these packages myself, but I know other people that find
them useful. `Pandas` is a data manipulation package, useful for
importing data files from a range of formats, into `NumPy` data
structures. `BioPython` provides some additional biology related data
structures and functions.
