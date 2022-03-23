# DDexec, the complete guide (still under construction)
Hi!

If you are here must be because you want to learn more about the problems I had to solve and how I solved them in order to take the project to where it is now. The code, mostly because of the language it is written in, is somewhat obscure, so I guess this document is also necessary to help people who want to contribute to the project. So hold my hand tightly because, oh boy, I have some things to tell ya.

## Introduction
The first thought I had that led to all of this was to find a vulnerable program in the system and exploit it in order to gain the ability to make syscalls. Then, naturally, it shifted just to the `mem` file. One big problem is that we can not write to an address that is not mapped in the address space of the process that owns the file. This implies that we need to `lseek()` over it, and from the shell the only way is using *dd*. Because only root and the owner of the `mem` file can write to it, we have to make dd exploit itself.

Broadly speaking, from the perspective of dd what happens is the following.
* Suddenly it has started existing, but shortly after it loses control, he himself has written in his stack and messed things up, triggering a stack-based buffer overflow and corrupting the saved instruction pointer. At this point he realizes there is no coming back. There, life explained.
* The truth is that now it is going through a _retsled_ that ends up in a `read() + mprotect()` ROP. It will `read()` a shellcode, give it permissions of execution and jump into it.
* This shellcode will make `mmap()` calls to allocate space and then will load the loader and the binary in this space. Another important thing it has to do is initialize the stack with the arguments and the auxiliary vector. And, finally, jump to the loader's entry point.
* The loader will load the libraries the binary needs, link them and start executing the program. At this point dd is almost completely forgotten (its mappings remain there like some vestigious appendix on an animal).

Over the next sections we will look at all the minutiae that revolve around these seemingly simple steps.

## Buffer overflow
Okay, we want to trigger a stack-based buffer overflow, so we need to choose a function to overflow. I think the most intelligent option is to make `write()` overflow itself. `write()` is a great option because it has no canary (because how on earth is it going to have a buffer overflow??) and, right after we have corrupted a bunch of data from the stack (that is just what a buffer overflow means), we are already in control of the process. If, with these data corrupted, we returned to the binary's functions, the most likely thing to happen is that at some point it would crash before we can redirect the execution flow where we want.

Therefore we need to know the position in the stack where the saved instruction pointer for `write()` is located. For this we need to disable ASLR, which can be done using the `setarch` command, which performs a `personality()` syscall, effectively disabling ASLR for this process.

Now that the address space is predictable we need to study how much does the position of the stack vary across versions and compilations of the dd binary. Since the environment size differs between systems we should also run dd without environment using `env -i`. Experimentally we can determine that (unless we supply a very a long command line) the position that we are interested on only fluctuates a small number of bytes, and that it is always located on the last page of the stack. We can then resolve to simply use a _retsled_, which will account perfectly for this fluctuations. In fact, the calls that dd makes to `write()` are limited to 4kiB, this is perfect, we have already tracked down the position we want to overwrite to much less than one page, so if we can write an entire page is just perfect.

In a nutshell, we run dd with argument `seek` equal to the address that we want to write to and with the parameter `oflag=seek_bytes` (because we don't want to seek blocks of 512 bytes). Okay, here I had a small problem, testing the idea I saw that dd makes first a `ftruncate()` over the file and tries to make it of the same size as the offset `seek` we gave it. This offset is an stack address, so it is a really high value, and the call fails with EFBIG (File too large), which made dd finalize. At this point I thought that the technique may be impossible, but fortunately with the option `conv=notrunc` we can prevent this undesirable behaviour.

## First lines
The script starts gently, with the definition of a couple of variables, but suddenly it just turns into havoc with the egregious definition of the nastiest functions you have ever seen. Welcome to shell scripting.

Said variables are simple configuration variables that helped me do the work easier. `filename` is there mostly because I had to try this script in several dd binaries. `write_to_addr` soon will be removed, I think. And `DEBUG` is really useful when the shellcode just will not work and the info from `strace` is not enough; its usage is detailed in the code.

Ignoring all this functions scroll past them. Here you can see what would be the `main()` function if it were a C program. Here you can see basic stuff: the first line is just to read the binary through the stdin and save it in the `bin` variable; the subsequent few ones are just to determine if the system we are on has `setarch` or `linux64` (busybox); the next `if` detects if we are running in zsh to configure it to behave properly with the word splitting.
```shell
# Program we are trying to execute
read -r bin

if [ $(command -v linux64) ]
then
    noaslr="linux64 -R"
elif [ $(command -v setarch) ]
then
    noaslr="setarch `uname -m` -R"
else
    echo Error: I need some tool to disable ASLR. >&2
    exit
fi

# Make zsh behave somewhat like bash
if [ -n "$(/proc/self/exe --version 2> /dev/null | grep zsh)" ]
then
    setopt SH_WORD_SPLIT
    setopt KSH_ARRAYS
fi
```

Well, the good stuff starts now.

```shell
# dd's mappings
dd_maps=$($noaslr $filename if=/proc/self/maps 2> /dev/null)
# Where is the dd binary loaded without ASLR
dd_base=0000$(echo "$dd_maps" | grep -w $(readlink -f $filename) |\
              head -n1 | cut -d'-' -f1)
```
Run a dd without ASLR with input pointing to its `maps` file and output pointing to stdout, with this ease we already know all we need to know about the space address of the process we want to exploit. Using this information we can obtain the base address of the dd binary loaded in memory. `readelf -f` is needed because the kernel uses the canonical path to the file and `filename` probably is not the canonical path (_e. g._ `/bin` may be a soft link pointing to `/usr/lib`, or even `dd` itself may be a soft link, like in busybox-based distributions).

With this information we enter `craft_payload2()`. This function creates the second payload, _i. e._ the shellcode, and the data that the shellcode reads.
```shell
## 2nd payload: Shellcode, needed parts of the binary & stack's initial content
payload2=$(craft_payload2 "$@")
sc_len=$(echo $payload2 | cut -d' ' -f1)
interp=$(echo $payload2 | cut -d' ' -f3)
payload2=$(echo $payload2 | cut -d' ' -f2)
```

