Congrats you have a unknown firmware container and not only one but multiple files of the same container type.
First you will try to discern common and uncommon bytes between the containers. Any magic or other useable info for a file type will be shared among all files and usually at the same offset. To identify common bytes you can either "look on the files" or use tooling to help your poor eyes to find them faster. Luckily in about XX % of the cases (XX being somewhere in the 80s, according to my experience) the magic will be at the very start of the binary (think of `ELF` in elf binaries). As existing tool for help I would propose *binwalk* with **-W** flag. You can also write some short python script to identify common bytes.

Let's look at an example:

```
$ xxd -c 32 -l 64 TL-MR3420_5_1.2.0.bin.enc                                                     
00000000: 5344 4e00 0105 3038 2e34 362e 3433 0000 59b1 c160 0012 d1a4 0017 860d 3cf6 da46  SDN...08.46.43..Y..`........<..F
00000020: 482b 7343 5543 6d61 392d 5461 7160 7856 395e 6f29 3030 3030 3042 6d65 2a61 3030  H+sCUCma9-Taq`xV9^o)00000Bme*a00
$ xxd -c 32 -l 64 TL-MR3420_5_1.3.0.bin.enc 
00000000: 5344 4e00 0105 3137 2e30 392e 3432 0000 5a29 c7f0 0006 9930 0008 3f7c 4385 b248  SDN...17.09.42..Z).....0..?|C..H
00000020: 482b 7343 5543 6d61 392d 692d 664d 4d3f 3365 7d73 3030 3030 3042 6d65 2a61 3030  H+sCUCma9-i-fMM?3e}s00000Bme*a00
$ xxd -c 32 -l 64 TL-MR3420_5_1.4.1.bin.enc 
00000000: 5344 4e00 0105 3137 2e32 352e 3436 0000 5b46 7de0 0006 9942 0008 3f93 7f8e 9386  SDN...17.25.46..[F}....B..?.....
00000020: 482b 7343 5543 6d61 392d 587d 6a7b 557b 2b49 3e3b 3030 3030 3042 6d65 2a61 3030  H+sCUCma9-X}j{U{+I>;00000Bme*a00
```

You can see there are a total of 12 bytes shared among all three container files.
- The first 5 bytes look most promising, since they represent the largest shared block and at least the first three bytes are ascii letters.
- The 7th and 8th shared byte are also consecutive, but looking at their surroundings reveals them to be part of a larger ascii string that might represent some version and is not completely shared among all files
- Shared bytes 9 and 10 are both "Zero" bytes and might represent some padding while numbers 11 and 12 could be most significant bytes of a 32-bit integer.

While it would be possible to develop a magic signature for any or all of these bytes, a sensible way would be to either
1) take the first 5 bytes (better chance to avoid false positives)
2) take only the first 3 bytes (better chance to avoid false negatives)
having more containers at hand could help choosing correct. We will take the former (5 bytes) approach in this case study.