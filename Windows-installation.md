# Cygwin

Install Cygwin including the following packages:

- automake
- bison
- colorgcc
- curl
- gcc-g++
- gcc-core
- git
- gnupg
- libreadline7
- libreadline-devel
- libtool
- libcrypt-devel
- libffi-devel
- libpq-devel
- libiconv-devel
- libyaml-devel
- libyaml0_2
- libsqlite3-devel
- make
- mingw64-i686-gcc-g++
- nano
- ncurses
- openssh
- openssl
- openssl-devel
- patch
- postgres-devel
- readline
- unzip
- zlib
- zlib-devel
- sqlite3
- mingw64-x86_64-gcc

# RVM

Start a Cygwin shell and install RVM:

```
$ curl -sSL https://get.rvm.io | bash -s stable
```

Restart your shell and install Ruby:

```
$ rvm install ruby-2.4.1
```

Create a gemset:

```
$ rvm use ruby-2.4.1@openwebslides --create
```

# Platform

Clone the repository:

```
$ git clone https://github.com/OpenWebslides/OpenWebslides
```

Follow the steps in the [README](https://github.com/OpenWebslides/OpenWebslides#getting-started).