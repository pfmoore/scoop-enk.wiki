This page covers more than just the packages hosted in this bucket. It's a list of the packages I find most generally useful in scoop in general, with some notes on how they are set up.

Packages I have installed:


  * 7zip
  * ctags
  * fd
  * fzf
  * gcc
    <br/>
    Rather than add shims, this adds the application binary directory to `PATH`. This means that it adds a number of DLLs, which I'm slightly uncomfortable about.
  * goawk
    <br/>
    From this bucket
  * graphviz
  * jq
  * nuget
  * pandoc
  * ripgrep
  * rush
    <br/>
    From this bucket
  * spigot
    <br/>
    From this bucket
  * sqlite
  * unzip
  * xsv
  * zip

Packages I might install, but don't have by default

  * lilypond

Packages I *don't* have installed

  * busybox
    <br/>
    I would like this, but it adds shims for every command it provides. I'd prefer a version that only provided the `busybox` command, as I have better versions of some of the utilities.
  * file
    <br/>
    Older version, from gnuwin32.
  * coreutils
    <br/>
    From msys
  * grep
    <br/>
    Older version, from gnuwin32
  * tar
    <br/>
    From msys

To be investigated

  * postgresql
  * sumatrapdf (extras)
  * sysinternals (extras)
  * mobaxterm (extras)
  * java (in general)
  * yasm
  * windirstat (extras)
  * spacesniffer (extras)
  * tidy
  * docker, vagrant, packer

Gnu tools

From https://bitbucket.org/pmoore/win64

* libiconv
* zlib
* bzip2
* gzip
* xz
* lzo
* libxml2
* gmp
* mpfr
* libidn
* openssl
* pcre
* libarchive
* sed
* bc
* wget
* grep
* diffutils
* autoconf
* automake
* mingw-libgnurx
* file
* coreutils
* gawk
* recutils
* gcal


Things I'd like to package for myself

  * vim
  * coreutils
  * sed
  * diffutils