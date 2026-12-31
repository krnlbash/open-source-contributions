# Open source contributions

Patches of mine that were merged into projects other people use. Every row links to the commit, so you can check it yourself.

| Project | What I fixed | Merged | Proof | The story |
|---|---|---|---|---|
| **glibc**, the GNU C library | 13 functions, `memcpy` and `fread` among them, could silently lose their buffer overflow check in programs built with Clang | 31 December 2026, for 2.45 | [commit `fe05cb2c`](https://sourceware.org/git/?p=glibc.git;a=commit;h=fe05cb2c56dc2c2977a11821c38d57773ed5de82), [bug 35247](https://sourceware.org/bugzilla/show_bug.cgi?id=35247) | [glibc-clang-fortify-gap](https://github.com/krnlbash/glibc-clang-fortify-gap) |

The glibc fix builds on a patch by Adrian Ratiu, based on earlier work by George Burgess with contributions from Andrej Shadura. I added three functions, wrote the regression test and carried it through review. I used AI tools along the way, including Claude, and said so on the mailing list.

Only merged work goes here.

Made by [Muhammad Abdullah Maaz](https://github.com/krnlbash).
