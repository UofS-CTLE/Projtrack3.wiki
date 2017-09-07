As of the initial Alpha release, management functions are handled by a wrapper script `build.sh` that simplifies processes such as cleaning, making migrations, running tests, and running those tasks in a series.

## The Bourne-Again Shell
`bash` is the default command-line shell used by many GNU/Linux distributions and UNIX derivatives, and is an essential tool to understand for programming or managing Projtrack. Any Bourne-compatible shell may be used for development, such as `bash`, `zsh`, `sh`, or any other such program. `bash` may be accessed on FreeBSD, any GNU/Linux, macOS, and the Linux Subsystem for Windows, or by using MinGW or Cygwin on Windows. Note that Projtrack's Django development server may not function correctly on any `bash` environment on Windows.

On *NIX, from a regular graphical desktop most installations, including macOS, call this Terminal. Windows will likely refer to this as `bash` or `cygwin`. 
