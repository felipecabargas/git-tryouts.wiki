by **Alfonso Cabargas Madrid** | [felipe.cabargas@gmail.com](mailto:felipe.cabargas@gmail.com)


##INSTALACIÓN `--join-the-dark-side-we-have-cookies`

###OS X

##### Descarga

1. Descarga el instalable de git en [git-scm.com/download/mac](http://git-scm.com/download/mac)
2. Corre el archivo `.pkg`

##### Homebrew
```
$ brew install git
```
<br />
---
###Linux

##### Debian/Ubuntu
```
$ apt-get install git
```

##### Fedora
```
$ yum install git
```

##### Gentoo
```
$ emerge --ask --verbose dev-vcs/git
```

##### Arch Linux
```
$ pacman -S git
```

##### openSUSE
```
$ zypper install git
```

##### FreeBSD
```
$ cd /usr/ports/devel/git
$ make install
```

##### Solaris 11 Express
```
$ pkg install developer/versioning/git
```

##### OpenBSD

```
$ pkg_add git
```

<br />
---
###Windows

Descarga el instalable desde [git-scm.com/download/win](http://git-scm.com/download/win) y ejecuta el archivo `.exe`

<br />
##CONFIGURACIÓN `--shut-up-and-commit`

<br />
Dile a `git` con que nombre identificar tus commits (esto setea la etiqueta author de los archivos `Diff`:  

```bash
$ git config --global user.name "Someone Realname"
```

<br />
Dile a `git` que dirección de correo electrónico asociar a tus commits. 

```bash
$ git config --global user.email "someone.realname@example.com"
```