**This guide assumes you have built SM64 Decomp before. If you have not, follow the HackerSM64 guide.**
https://github.com/HackerN64/HackerSM64/wiki/Installing-HackerSM64

**How to set up**
1) Open Ubuntu / Turn on your Linux PC
2) `git clone https://github.com/Rovert64/Mario-in-the-Multiverse MITM`
3) `cd MITM`
4) Put `baserom.us.z64` in the repo as usual
5) `make -j`
6) You will get an error during building

``src/game/ability.c:53:10: fatal error: text_strings.h: No such file or directory
   53 | #include "text_strings.h" //IGNORE THIS ERROR, make -j AGAIN
      |          ^~~~~~~~~~~~~~~~
compilation terminated.
make: *** [Makefile:830: build/us_n64/src/game/ability.o] Error 1
make: *** Waiting for unfinished jobs....``

Ignore this error and run `make -j` again. This error only appears when you do a `make clean`.
7) The ROM will build to `mitm.z64`

**Creating a new branch**
1) Wait for Rovert to add you as a GitHub collaborator
2) Create a branch on the GitHub.com page
![](https://cdn.discordapp.com/attachments/1100594223654383736/1100595186683367537/image.png)
![](https://cdn.discordapp.com/attachments/1100594223654383736/1100595598350102618/image.png)
3) Back in your GitHub terminal, run `git pull` to receive the new branch
4) `git checkout branch_(your group letter)`
5) You are now working in your own separate version of the repository!