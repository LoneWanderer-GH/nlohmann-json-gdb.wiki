Here we'll see how to obtain a GDB version that supports Python on a Raspberry Pi 3 Raspbian version.

- [Version check: raspbian version used](#version-check--raspbian-version-used)
- [Test if gdb supports python](#test-if-gdb-supports-python)
- [Install gnat](#install-gnat)
- [Install GDB](#install-gdb)
  * [Download](#download)
    + [Install](#install)
      - [Check readme](#check-readme)
    + [Perform the build](#perform-the-build)
    + [Perform installation](#perform-installation)
    + [Check path GDB versus newly built GDB](#check-path-gdb-versus-newly-built-gdb)

***

# Version check: raspbian version used

```lsb_release -a```
returns
```
Distributor ID:	Raspbian
Description:	Raspbian GNU/Linux 9.11 (stretch)
Release:	9.11
Codename:	stretch
```

# Test if gdb supports python

By default, the gdb on my Raspbian was:

```gdb -version```

```
GNU gdb (Raspbian 7.12-6) 7.12.0.20161007-git
Copyright (C) 2016 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.  Type "show copying"
and "show warranty" for details.
This GDB was configured as "arm-linux-gnueabihf".
Type "show configuration" for configuration details.
```

It did not support python (!) :

```
(gdb) python print("foo")
Python scripting is not supported in this copy of GDB.

(gdb) help python
Evaluate a Python command.

Python scripting is not supported in this copy of GDB.
This command is only a placeholder.
```

Funny thing, typing python in the gdb console opened a subterminal:

```
(gdb) python
>
>print("Foo")
>
```
looks like a fake python console was opened. ctrl+c kill it and brought me back to the gdb console.


---

# Install gnat

`sudo apt-get install gnat`

I had a strange `apt-get` output line indicating that `gdb` would be removed. I continued anyway, and in the end I still had a gdb command avaible.

# Install GDB

Here I chose to install GDB 8.3 from the [GDB download page](https://www.gnu.org/software/gdb/download/)
The whole procedure generates lots of logs and took more than 01h00

## Download

Create a directory for download
```
mkdir ~/gdb_install
```

Go into and download:
```
wget ftp://sourceware.org/pub/gdb/releases/gdb-8.3.1.tar.xz
```

Unzip the file, a folder gdb-8.3.1 should appear, go into it
```
cd gdb-8.3.1
```

### Install

Following the README file instructions, build the whole GDB.  If you are a seasoned developer and Linux user, I strongly suggest you to read the README since it could alter your existing build systems.

#### Check readme
```
cat README
```
returns the content of the readme file to your console, sometimes its more convenient that a vi/vim/nano console file editor.

### Perform the build

Configure and build GDB (it might take a while, more than 01h15 on my raspi 3)
```
./configure && make
```

Depending on your tool chain, you might see some compilation hints like the following one (info or warnings)
>     note: parameter passing for argument of type ‘__gnu_cxx::__normal_iterator<token_and_value*, std::vector<token_and_value> >’ will change in GCC 7.1`
>    
>     progspace.h:314:47: warning: ‘*((void*)(& maybe_restore_inferior)+16).scoped_restore_current_program_space::m_saved_pspace’ may be used uninitialized in this function [-Wmaybe-uninitialized]`

### Perform installation

Then install the built version:
```
sudo make install
```

the `sudo` is important, without it you might get bumped out with:
```
 /bin/mkdir -p '/usr/local/share/info'
/bin/mkdir: impossible de créer le répertoire « /usr/local/share/info »: Permission non accordée (Permission denied)
```

Then, well... `make install` screwed up with this:

>     /home/pi/gdb_install/gdb-8.3.1/missing: 81: /home/pi/gdb_install/gdb-8.3.1/missing: makeinfo: not found
>     WARNING: 'makeinfo' is missing on your system.
>              You should only need it if you modified a '.texi' file, or
>              any other file indirectly affecting the aspect of the manual.
>              You might want to install the Texinfo package:
>              <http://www.gnu.org/software/texinfo/>
>              The spurious makeinfo call might also be the consequence of
>              using a buggy 'make' (AIX, DU, IRIX), in which case you might
>              want to install GNU make:
>              <http://www.gnu.org/software/make/>
>     Makefile:486 : la recette pour la cible « gdb.info » a échouée


so, I installed texinfo:

```
sudo apt-get install texinfo
```

and retry:

```
sudo make install
```

It is not by default in the path, but `cat README` tells us:
>     To install them (by default in /usr/local/bin, /usr/local/lib, etc),
>     then do:
>        make install

So we check:

```
ls -al /usr/local/bin | grep gdb
```

returns the newly created files:

>     -rwxr-xr-x  1 root staff 3,2K avril 20 22:03 gdb-add-index*
>     -rwxr-xr-x  1 root staff 4,6M avril 20 22:04 gdbserver*
>     -rwxr-xr-x  1 root staff  79M avril 20 22:03 gdb*


Testing:

```
/usr/local/bin/gdb --version
```

returns

>     GNU gdb (GDB) 8.3.1
>     Copyright (C) 2019 Free Software Foundation, Inc.
>     License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
>     This is free software: you are free to change and redistribute it.
>     There is NO WARRANTY, to the extent permitted by law.

Now we check python:

```/usr/local/bin/gdb```

>     GNU gdb (GDB) 8.3.1
>     Copyright (C) 2019 Free Software Foundation, Inc.
>     License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
>     This is free software: you are free to change and redistribute it.
>     There is NO WARRANTY, to the extent permitted by law.
>     Type "show copying" and "show warranty" for details.
>     This GDB was configured as "armv7l-unknown-linux-gnueabihf".
>     Type "show configuration" for configuration details.
>     For bug reporting instructions, please see:
>     <http://www.gnu.org/software/gdb/bugs/>.
>     Find the GDB manual and other documentation resources online at:
>         <http://www.gnu.org/software/gdb/documentation/>.
>     
>     For help, type "help".
>     Type "apropos word" to search for commands related to "word".

Then :

>     (gdb) help python
>     Evaluate a Python command.
>     
>     The command can be given as an argument, for instance:
>     
>         python print (23)
>     
>     If no argument is given, the following lines are read and used
>     as the Python commands.  Type a line containing "end" to indicate
>     the end of the command.
>     
>     (gdb) python print("Foo")
>     Foo

### Check path GDB versus newly built GDB

*Now that is weird*
```which gdb```
gives

>     /usr/local/bin/gdb

```gdb --version```

gives:
>     GNU gdb (Raspbian 7.12-6) 7.12.0.20161007-git
>     (more lines)

and

```
/usr/local/bin/gdb --version
```

gives:
>     GNU gdb (GDB) 8.3.1
>     (more lines)

So there is some kind of collisions between the gdb exe ?!

**After reboot, everything went fine:**

```gdb --version```

gives:
>     GNU gdb (GDB) 8.3.1
>     (more lines)

