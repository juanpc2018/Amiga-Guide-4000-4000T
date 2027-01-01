# Amiga Guide 4000D / 4000T

"from Zero to Hero" </br>

**v0.00001011** </br>

This is a compilation / combined knowledge of many websites, </br>
Condensed as much as possible "for Beginners". </br>

## Background History

[Amiga 4000 (1992-1994)](https://en.wikipedia.org/wiki/Amiga_4000) Desktop & Tower [A4000T (1994-1996)](https://en.wikipedia.org/wiki/Amiga_4000T) </br>
were the last & best Amiga made around Motorola 68K 030 040 CPU's, </br>
has optional 3rd party accelerator boards that allow different kinds of CPU upgrades: </br>
ARM "68K 040 SW Emulation", FPGA, Real Motorola [68060](https://en.wikipedia.org/wiki/Motorola_68060) & 604e PowerPC CPU's </br> 
[Amiga 500 (1987-1992)](https://en.wikipedia.org/wiki/Amiga_500) / [1000 (1985-1987)](https://en.wikipedia.org/wiki/Amiga_1000) / [2000 (87-91)](https://en.wikipedia.org/wiki/Amiga_2000) / [600 (92-93)](https://en.wikipedia.org/wiki/Amiga_600) / [1200 (92-96)](https://en.wikipedia.org/wiki/Amiga_1200) were more common = most games were designed for Kickstart 1.3 ROM & 68000 CPU. </br>
Units made is Uknown, official production dates are between 1992 & 1996, but i've seen Amiga 4000T made in [1997.](https://www.youtube.com/watch?v=bNhu-3rPZCg&t=146s) </br>

There were changes over the years to accomodate New technologies: better graphics like [AGA](https://en.wikipedia.org/wiki/Amiga_Advanced_Graphics_Architecture), Arcade inspired custom chips. </br>

Arcade machines were $10k usd. in late 1980's/early 1990's = ~$27k in [2026](https://www.usinflationcalculator.com/) </br>
Dual CPU's, Dedicated Sprite / Graphics accelerator, 3 boards, some had 5 sound engines, but 1 trick pony. </br>

Amiga was inspired by Arcade technology, but Cost Reduced "Swiss Army Knife". </br>
Commodore 64 was a 10k to 23k Trick Pony, even few people had all titles. </br>

LemonAmiga Database has [<500 titles](https://www.lemonamiga.com/games/list.php?list_hardware=AGA) for AGA chipset, because AGA was released in (1992) vs. Original Chipset in 1987, </br>
all games for [CD32](https://en.wikipedia.org/wiki/Amiga_CD32) are AGA, Amiga 4000 has a [floppy](https://archive.org/details/CD-Boot_v1.0_19xx_Amiga_Legal_Emulation_PD) that allows to [boot](https://web.archive.org/web/20040302093826/http://www.funtime-world.de/arena/AmigaArenaCDBoot.DMS) CD32 CD's. </br>
[CD32](https://en.wikipedia.org/wiki/Amiga_CD32) has a [Chunky Pixel](https://en.wikipedia.org/wiki/Packed_pixel) to Bit plane accelerator / converter: [AKIKO IC](https://www.youtube.com/watch?v=I-QAhxMhb5Q&t=1213s) </br>
Amiga 1200/4000 requires a Fast CPU to do the conversion on CPU, </br>
but A4000/T allows Zorro-3 [RTG](https://en.wikipedia.org/wiki/Retargetable_graphics) graphic cards. </br>
[AGA](https://en.wikipedia.org/wiki/Amiga_Advanced_Graphics_Architecture) is the basic on-board GPU on A1200 & A4000/T, </br>
more advanced vs. previous generations: C64 [VIC-II](https://en.wikipedia.org/wiki/MOS_Technology_VIC-II) Amiga OCS 500/1000/2000 & 3000 [ECS](https://en.wikipedia.org/wiki/Amiga_Enhanced_Chip_Set) </br>
Late Amiga 2000 Rev. boards can be upgraded to ECS, early had mixed chipset: </br>
ECS Agnus Chip: 8372B. </br>
ECS Denise Chip: 8373R4 + KickStart 2.04 or higher, </br>
but A1200 & A4000 are Next Gen: Zorro-3, AGA. </br>
Vampire V4 SuperAGA is Unofficial / proposed Next Gen. </br>
[AGA-Storm](https://astair86.itch.io/aga-storm) allows Amigas without AGA 500/600/1k/2k to have AGA using PiStorm Pi3/4 </br>

The Only mistake in the Amiga, in my opinion was removing the [SID 6581](https://en.wikipedia.org/wiki/MOS_Technology_6581) Analog Audio Synth from the C64 / C128/D / [C65](https://en.wikipedia.org/wiki/Commodore_65) </br>
Around same era, PC's were having Yamaha 4-Op Synths "Adlib compatible", MIDI Roland MT-32, up to 32MB Waveform GM Sampler soundcards AWE64 based on E-mu / Ensoniq technology. </br>
Some rare Sierra games also support Casio CZ-101 synth, instead of Roland MT-32 </br>
there are several emulations available: FPGA MISTER, x86_64 for Mac & Win VirtualCZ "stand alone", & others from Arturia. </br> 

Motorola also did changes to the 68K 000 CPU: [020](https://en.wikipedia.org/wiki/Motorola_68020) [030](https://en.wikipedia.org/wiki/Motorola_68030) [040](https://en.wikipedia.org/wiki/Motorola_68040) [060](https://en.wikipedia.org/wiki/Motorola_68060) to increase speed, less common instructions were removed, </br>
architectures were combined: 040 = 030 + [68882](https://en.wikipedia.org/wiki/Motorola_68881) FPU "80387" </br>
others were splitted: LowCost versions with "No-FPU", No MMU. </br>
060 was redesigned for [SuperScalar](https://en.wikipedia.org/wiki/Superscalar_processor) architecture, like SGI RISC CPUs </br>
with dual pipelines "Pseudo-Parallelism / early pre-Dual Core era" </br>
transistor technology was improved with every revision </br>
many improvements were made, but... 100% backward compatibility was lost. </br> 
some SW designed for Kickstart ROM v1.3 & 68K 000 CPU's  </br>
have weird issues, or don't work on newer A4000 / A1200 with AGA, 060, Kickstart ROM v3.1 </br> 
in 1993 a software called ReloKick [v1.41](https://archive.org/details/ReloKick_v1.41_1994_Geesus) & [1.4a](https://archive.org/details/ReloKick_v1.4a_1994_DCS) </br>
was made to create a soft-compatibility layer: </br>
Emulate Kickstart 1.3 ROM in RAM on Newer [Kickstart](https://en.wikipedia.org/wiki/Kickstart_(Amiga)) </br>
SW came with [CU Amiga Magazine issue 037 - March 1993](https://archive.org/details/cuamiga-magazine-037/page/n11/mode/2up) </br>
Requires minimum 1MB of FastRAM, Today thats Not a problem, most CPU accelerator boards have plenty of FastRAM. </br>
there are modifications for the A4000 to breakthrough the 16MB FastRAM Limit w/o CPU Accelerator to 64MB & [112MB](https://drive.usercontent.google.com/download?id=15nFvyg4oYhQpE3a8nD3mrfQDS_BrZPch&export=download) </br>
ReloKick is Not available on [aminet website](https://aminet.net/) "AmigaOS AppStore" Pre-PPA Repository, Nor A-EON OS4 appstore. </br>

A4000 is pre-TCP/IP, pre-SSL </br>
there are several Ethernet 100Mbps cards available for Zorro slots, </br>
but requires several SW to connect to modern internet websites like: Aminet directly. </br>
[iBrowser](https://www.ibrowse-dev.net/download.php) has CPU SSL emulation layer </br>
Newer generation CPU Accelerator boards like [Z3660](https://github.com/shanshe/Z3660) have SSL HW decoder + FPGA board. </br>
New ZZ9000 GPU firmware update also has planned SSL HW Accelerator / Decoder. </br>

to trasfer files from FreeDOS / MS-DOS "FAT16/32" Floppy to Amiga FastFileSystem "FFS" </br>
AmigaOS has an emulator, does Not start by default at boot. </br>
Amiga also had Bridge Boards that allow to emulate a PC XT 8088, 8086, 286, 386, 486slc </br>
2 computers in 1 Box, running simultaneusly, capable of transfering files back & forth, like a Virtual Machine but Real HW. </br>

Amiga Floppy were 880k vs. [IBM PC](https://en.wikipedia.org/wiki/List_of_floppy_disk_formats#Logical_formats) 740KB because: </br>
Amiga does Not have Sectors inside each track, only 1 at Start & End of each Track, writting a cotinious track. </br>

Other ways: "writing Amiga 880k floppy directly on Mac/PC/Linux" has different options:  </br>
HW [KryoFlux Floppy emulator](https://kryoflux.com/?page=kf_features) </br>
[GreaseWeazle](https://github.com/keirf/greaseweazle).[RetroFuzion](https://www.retrofuzion.com/products/greaseweazle-deluxe-kit), ArduinoBridge & others. </br>
SW: [Amiga Explorer](https://www.amigaforever.com/ae/) machine-to-machine communication using serial port, or USB Bluetooth (RS-232) adapters, </br>
DrawBridge, FloppyBridge for WinUAE, </br>
Gotek USB Floppy Emulators "STM32" with optional [HxC Firmware](https://hxc2001.com/docs/gotek-floppy-emulator-hxc-firmware/pages/firmware-update.html), [Cortex](https://cortexamigafloppydrive.wordpress.com/) Firmware, [FlashFloppy](https://github.com/keirf/flashfloppy) FirmWare, converting files to .adf image format, using Xcopy or similar Amiga SW, [EasyADF](https://www.easyadf.com/index.php?currency=USD), Reading on PC: [Disk2FDI](http://www.oldskool.org/disk2fdi/trial.html) </br>
WinUAE, FS-UAE, E-UAE "Linux" </br>

A1200 has "the same" AGA Graphics custom chip like A4000 in a compact format, </br>
like Atari Falcon 030 vs. Atari Mega or TT030 </br>
"All-In-One Keyboard" </br>

Amiga has a SW called ShapeShifter that allows to run macOS 7.1 to 8.1 for Motorola 68K CPU's </br> 
["The Fastest Mac is an Amiga"](https://odysee.com/@RMCretro:9/the-fastest-apple-mac-is-an-amiga-fact:2) </br>
Apple, Amiga & AtariST had Unix OS called: A/UX & AMIX </br>
some claim Classic Macs were locked in ROM so it cannot be upgraded to 060 CPU's </br>
because Mac was moving to PPC, did Not wanted comptetition. </br>

Early 4000D "Desktop" (1992-1993) all had a battery that leak & damaged the boards </br>
several Amiga enthusiasts repaired the "survivors" from land fills & recycling centers </br>
some repairs are on several YouTube channels </br>
4000D (1992-1994) has different board revisions "was a work in progress" </br>
some repairs were not feasible "too much damage" thats how Recreation Boards were born. </br>
A4000-CR "Cost-Reduced" (1993-1994) leak battery was replaced with coin battery, No-leak. </br>

A4000T "Tower" has coin battery like -CR, there is only 1 Final Rev4 board, </br>
has built-in SCSI-2 NEC 53C710 controller, Desktop does Not have SCSI-2. </br>
A4000T Requires a different Rom Kickstart 3.1T with SCSI-2 drivers. </br>
A4000D has many optional 3rd party SCSI Cards available </br> 
schematics were reverse eng. and [recreation boards were made](https://scsi.me/#lineup)  </br>

Amiga 4000 / 3000 series have Zorro-3 Slots "faster" vs. A2000 Zorro-2 </br>
AGA video chipset like A1200 </br>
All Amigas come with a basic GPU, requires special 15KHz monitor, &/or scan converter + </br>
Rare DB23 adapter to DB15 VGA </br>
The A4000/T has standard AT Power supply "Efficiency 68%"  </br>
The "D" has a different PSU, different connectors. </br>

many Amiga store websites sell most parts for DIY or pre-built adapters, </br>
to adapt a Newer ATX >2.1 PSU to A4000/T boards for example. </br>

A3000 & A2000 have a similar story, </br>
were more common, easy to buy / find,  </br>
some recreated all custom chips in FPGA "drop in replacements"  </br>
[A3000 (90-92)](https://en.wikipedia.org/wiki/Amiga_3000) was recreated completely again in Hardware. </br>
A4000 still require custom IC's: D has socket, T is soldered to board. </br>
similar to C64 story, custom ICs were recreated in FPGA, ARM & CPLD like SID, GAL, PLD, Memory. </br>

When Apple transitioned to PPC, some Amiga developers also created Dual-CPU accelerator boards </br>
like Cyberstorm Mk3 with M68k 060 & PowerPC 604e </br>
AmigaOS4 was recompiled for PPC architecture, </br>
Newer Amiga X1000 X5000 machines for PowerPC were launched </br>
Those PPC had a CPU similar to PowerMac G5 "64-Bit" Single/Dual-Core versions </br>
but the CPU they chosed does Not have Altivec "MMX instructions" </br>
That was a major design flaw in my opinion of the X Amiga PPC generation. </br>
There are Modern PPC Cpus for embedded systems that contain Altivec. </br>

## GPU's
Older GPU's like [PicassoIV v1.2](https://amiga.resource.cx/exp/picasso4).[wiki](https://www.amigawiki.org/doku.php?id=en:expansion:av:picasso_iv).[bbah](https://bigbookofamigahardware.com/bboah/product.aspx?id=468).[sd](https://www.sophisticated-development.de/software/index.php/P-IV).[sch](http://amiga.serveftp.net/Schematics/VillageTronic/) & [Piccolo SD64](https://www.youtube.com/watch?v=bqqmQgWlQX0).[cx](https://amiga.resource.cx/exp/piccolosd64) </br>
based on Cirrus Logic [GD5446](https://theretroweb.com/chips/3888)BV-HC-A/B & [GD5434](https://theretroweb.com/chips/3858)-HC-A/B + custom FPGA, </br> 
were very desired because didnt had the 15KHz limitation, 4MB VRAM allows Hi-Res SVGA/XVGA Monitors. </br>
called [RTG](https://en.wikipedia.org/wiki/Retargetable_graphics) graphics card "Re-Traceable Graphics" </br>
New [RTG](https://en.wikipedia.org/wiki/Retargetable_graphics) GPU's like MNT [ZZ9000](https://www.youtube.com/watch?v=NTnixC5ym-o) latest Rev. take Amiga to the Next level. </br>
some PCI upgrade Riser cards like Mediator & Prometheus allow installing Voodoo PCI cards </br>
There are 3D Voodoo Replica cards, and FPGA replica FuryGPU card in development. </br>

[RTG](https://en.wikipedia.org/wiki/Retargetable_graphics) GPU's require Picasso96 driver: [v2.0 "Free" (1999)](https://aminet.net/package/driver/video/Picasso96).[emu](https://aminet.net/package/driver/video/P96Emu) or latest Paid [P96 v3.6.3](https://wiki.icomp.de/wiki/P96) version </br>
or... [CGX](https://en.wikipedia.org/wiki/Retargetable_graphics#CyberGraphX) CyberGraphX [v4 drivers](https://aminet.net/package/driver/video/CyberGraphX_4.3rc4) or [v3](https://aminet.net/package/driver/video/CyberGraphX3) or [old CD](https://archive.org/details/cu-amiga-super-cd-rom-19) </br>

RTG intercepts AGA signals from Zorro-3 video slot, and bypass the weird DB23 VGA output in most situations, </br>
but some AGA games can be "forced" to run in Native RTG "[CGX](https://en.wikipedia.org/wiki/Retargetable_graphics#CyberGraphX)" mode, installing: [NewMode v3.9](https://aminet.net/package/util/cdity/NewMode_V39.lha) </br>

Colonization, MegaBall 4, [SimAnt](https://web.archive.org/web/20010419000629/http://www.mcs.net/~kanep/www/simant.html), SimEarth.

Commodore Amiga Chipset: </br>
[VIC-II (1982)](https://en.wikipedia.org/wiki/MOS_Technology_VIC-II) "C64" -> [OCS (1985)](https://en.wikipedia.org/wiki/Amiga_Original_Chip_Set) -> [ECS (1990)](https://en.wikipedia.org/wiki/Amiga_Enhanced_Chip_Set) "A3000" -> [AGA (1992)](https://en.wikipedia.org/wiki/Amiga_Advanced_Graphics_Architecture) "A1200/A4000T/CD32" -> RTG Zorro-2/3 -> "CGX" </br>
Original Chipset -> Enhanced Chipset -> Advanced Chipset -> [Retraceable Graphics](https://everything.explained.today/Retargetable_graphics/) -> CyberGraphX </br>
3rd Party: Apollo Vampire V4 68k 080 -> SuperAGA </br>
similar to IBM evolution: </br>
[CGA (1981)](https://en.wikipedia.org/wiki/Color_Graphics_Adapter) -> [EGA (1984)](https://en.wikipedia.org/wiki/Enhanced_Graphics_Adapter) -> [VGA (1987)](https://en.wikipedia.org/wiki/Video_Graphics_Array) </br>

**There is 3 GPU roads/alternatives:** </br>
1) on-board AGA + DB23 to DB15 VGA adapter + flicker fixer "interlaced-to-> progressive scanline converter". </br>
2) Zorro-3 RTG graphics "High-Res color modes" </br>
3) Mediator / Prometheus PCI to Zorro adapter board: </br>
allows PCI cards like Voodoo, & drivers from [elbox](https://www.elbox.com) &/or CGX. </br>

PCI-to->Zorro adapter boards are popular among people using PowerPC CPU accelerator boards for AmigaOS4.1 Classic </br>
but... what is better? </br>
a New [Mirari PowerPC](https://www.youtube.com/watch?v=E4I0WHXPi2Q) machine, faster vs. upgrade Amiga 4000 with older/slower PowerPC 604e accelerators ? </br>

There is a popular 3D game called [Descent](https://www.hyperion-entertainment.com/index.php/where-to-buy/direct-downloads/182-descent-freespace-amigaos) for PowerPC & 68K. </br>
there is E-UAE PowerPC emulator that runs "native" on PowerPC Amigas, to boot OSX 10.5.9 Sorbet & older OSX for PPC. </br>
i've seen it working on X Amigas in some videos. </br>
PowerPC emulated on PowerPC runs much better vs. emulating PowerPC on x86_64 </br>
Apple Rosetta for OSX 10.6.8 SnowLeopard "MacPro (2006-2010)" has Latency emulating PPC OSX 10.5 Leopard & 10.4 Tiger </br>
Emulating a complete PowerPC on x86_64 has High Power consumption, because older CPU's dont have C-state energy levels, always running at 100%. </br>

#### Links: </br>
[CGX Dev Docs](https://github.com/FraBro1/CybergraphX-4-Dev/tree/main) from [old domain source](https://web.archive.org/web/20040609133957/http://home.earthlink.net/~mike.sherman/) </br>
[old Picasso96 website](https://web.archive.org/web/20040611233517/http://www.picasso96.cogito.de/) </br>
[old files](https://web.archive.org/web/20010410091511/http://www.mcs.net/~kanep/www/cgx.html) </br>
[old vgr.com CyberGraphX](https://web.archive.org/web/20040603055157/http://www.vgr.com/cybergfx/)
[old Zorro cards list](https://web.archive.org/web/20040616074402/http://www.vgr.com/cybergfx/boardtable.html) </br>

## HW 68K Alternatives: 
[Minimig.ca](https://www.minimig.ca/shop-2/) 1.98itx is a hybrid FPGA custom chip emulation board, with socket for a Real 68K CPU &/or compatible DIP accelerator boards: </br>
[TF536](https://alen.dreamhosters.com/terriblefire/tf536-info-and-installation/), Apollo [Firebird V4+](https://www.apollo-computer.com/firebirdv4.php), [Warp 560](https://amigawarp.eu/product/warp-560-turbo-board-with-cpu-socket/), [PiStorm500](https://pistorm.github.io/docs/hardware/), etc... </br>
[MIST 1.5/1.6](https://lotharek.pl/products.php?id=14) made by Lotharek in Poland "complete custom FPGA emulator" </br>
MISTer complete FPGA emulator based on [Terasic DE-10 Nano](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&No=1046) dev board + custom hats "i/o boards" </br>
Apollo [Vampire V4](https://www.apollo-computer.com/v4standalone.php) custom [64-bit](http://www.apollo-core.com/index.htm?page=family&tl=7) [080](https://wiki.apollo-computer.com/doku.php?id=apollo_core:start) FPGA CPU accelerator "060 compatible" + [Super-AGA](http://www.apollo-core.com/index.htm?page=chipset) "AGA" compatible </br>
small stand alone complete FPGA emulator or A6000 "All-In-One keyboard" like A600/A1200, & CPU accelerator boards for Vintage Amigas. </br>
[AmiCube v1.1](https://www.youtube.com/watch?v=hpB3OErhiJo) requires [mod/bodge](https://www.youtube.com/watch?v=4Cq31N7NH9M&t=1274s) wire [Full Bus Data lines](https://www.youtube.com/watch?v=4Cq31N7NH9M&t=528s) </br>
[SiDi128](https://www.youtube.com/watch?v=4Cq31N7NH9M&t=1359s) complete FPGA with [060 xSysinfo 0.12](https://www.youtube.com/watch?v=63MIVPYr8JI&t=548s) </br>
[Amibery](https://github.com/BlitterStudio/amiberry/releases) </br>
[EMU68AGA-Pi3 Bare Metal](https://github.com/futureretrofusion/EMU68AGA-Bare-Metal) </br>
[Pi4000](https://github.com/simplemusic-repo/Pi4000/releases) Bare Metal based on [Emu68k](https://github.com/michalsc/Emu68) </br>

## SOFTWARE
There are many ABANDONWARE software titles "TOSEC", websites like [Myabandonware](https://www.myabandonware.com/browse/platform/amiga/) </br>
there is also New developers like [Geezer games](https://mcgeezer.itch.io/) & [Metro Siege](https://metrosiege.com/download/beta/) </br>
if you search youtube "New Amiga Games in 2020 / 2021 / [2022](https://www.youtube.com/watch?v=KK9zg2Vh7AI)" there are several [youtube channels](https://www.youtube.com/@retrogamingdino) with links to the developers. </br>
Some developers improve older games with AGA graphics, unlocked FPS, taking advantage of CPU accelerator boards, RTG, More FastRAM </br>
others Port old [Arcade ROM](https://www.myabandonware.com/game/tetris-rk2) games to Amiga, like [Atari Tetris](https://github.com/jotd666/tetris). </br>
others create Open Source OS like CaffeineOS, [AROS](http://www.aros.org/), [Vision](https://www.aros-vision.de/download.html), [T2sde-Linux](https://dl.t2sde.org/binary/2025/), Debian 9, 10, 12 for 68K, etc... </br>

## DIY
If you buy a Replica board from one of the many Amiga sellers / stores, </br>
to replace the old damaged board "transplant components", create a New machine or to Repair. </br>

[Parts List](https://docs.google.com/spreadsheets/d/1czsNg6O3RXiB12KduvjW-nOGRPwfiWtYTnK7Xi-feMI/edit?gid=0#gid=0) </br>

### New HW machine or Software Emulators: </br>

Anyway Requires purchasing Legal Kickstart ROM's 1.3 to 3.1 from [AmigaForever Plus .iso](https://www.amigaforever.com/plus/) "Cloanto" </br>
ROMs 3.X with CAPITAL X, is "10" 3.10 ROM but that was an early jump. </br>
Later Hyperion created ROM's: 3.1.4 in (2018) </br>
Roms 3.2 in 2020 as Physical Purchase & <br>
ROMs 3.2.x as [Digital Download](https://www.hyperion-entertainment.com/index.php/where-to-buy/direct-downloads/327-amigaos-32) in (2026) </br>

IF buy Digital Downloads, and making a New machine: </br>
need to prepare the ROMs before Burning with a TL866-II+ or similar T48 Eprom Programmer </br>
2x Compatilble 40-pin UV Eresable Eprom's like: Am27C400 "4Megabit = 512KiloByte 8-Bit or 256KB at 16-Bit" </br>
& faster than <200ns access time. </br>

Change from Little.Endian "x86_64" to Big.Endian "68K" / "Swap Bytes Order" </br>
Split Single ROM images from Digital Download to fit 2x EPROMS </br>
because machine is 32-Bit but Roms are configured 16-Bit each. </br>
Atari TT / Falcon is 32-Bit but Roms are 8-bit each "4x smaller Eproms required" </br>

Optional a Zif-Socket adapter board, when using Eproms bigger than 40-pins, </br>
because TL866-II plus & T48 programmers only have 40-pins, </br>
or buy a T56 / T76 Programmer "No Adapter required" </br>
the fastest Eprom with >256KB at 16-Bit & 40-pins should be fine. </br>
used UV eproms have a long life but require a special UV Eraser. </br>

1. [AmigaForeverPlus 1.3 -> 3.1 ROMs](https://www.amigaforever.com/plus/)
2. [Hyperion 3.2.x ROMs](https://www.hyperion-entertainment.com/index.php/where-to-buy/direct-downloads/327-amigaos-32)
3. prepare Roms: "Swap Bytes & Split" Not needed using UAE Emulators.
4. buy or diy a Zif-socket adapter for TL866-ii+ / T48 "more than 40-pins" *Not needed with proper size ROM's.
5. Buy 2 Roms. "if making a New machine"
6. Burn 2 Roms with TL866-II+ / T48 or similar Eprom Programmer.

Alternate: if UV Eraseable ROMs are "Hard to Find" or Expensive </br>
there is also the Project [OneROM](https://onerom.org/) that Emulate EPROMs based on STM32 "40-pins Required" for A4000T </br>
there are modifications that allow to use Bigger than >512KB ROM's, like 27C800, 27C160 </br>
ther are other adapters that allow dual or multiple ROMs at Boot, similar to Easy Flash 3 Cartridge for C64 or C64U </br>

There are UV Ereseable Eproms without UV Window = One Time Programmable, Not to be confused with EEPROMS Electric Ereseable Eproms. </br>
UV Eraseable Roms do Not Erase Fast with LED UV-A Flashlights at ~365nm </br>
Some Chinese sellers have a Proper UV-Eraser Plastic Box, IF buy USED UV Eproms </br>
UV Eraseable Eproms are designed to last much more than Flash ROMs, does Not have the problem f "Write Times" nor "Temperature", nor Static </br>

The Proper UV-Eraser contains a 6" Pure Quartz vacuum tube like [Fluorescent lamps](https://en.wikipedia.org/wiki/Fluorescent_lamp) with 2 or 3 Mercury 3mm BallBearings's inside, Transparent, No Phosphor coating inside. </br>
High Voltage "120v" Evaporate Mercury, Mercury Glow like [Neon signs](https://en.wikipedia.org/wiki/Neon_sign) & generate a >200nm Peak [UV-C](https://en.wikipedia.org/wiki/Ultraviolet_germicidal_irradiation) </br>
Human Eyes cannot see 200nm, but also generates Harmonics / Resonances around ~450nm "Cyan Blue" Visible, </br>
Requires ~10 minutes. </br>
Using direct Sun requires much more time because Ozone Layer Blocks UV-C </br>
indors a Normal Glass Blocks UV-C, but allows UV-B/A </br>
Placing a Black piece of Tape over the [Quartz UV Window](https://en.wikipedia.org/wiki/EPROM#Gallery) = moving the tab on a Floppy = ["Write Protect"](https://en.wikipedia.org/wiki/Write_protection#Examples) </br>

## IDE vs. SCSI-2

Mechanical IDE & SCSI HDD's are most gone / damaged, but.. </br>
there are CompactFlash CF or SD to IDE & SCSI-2 adapters: </br>
RaSCSI, PiSCSI, ZuluSCSI, XT-IDE "8-bit", AT-IDE "16-bit" </br>
there is SSD SATA-to->IDE & [SATA-to->SCSI](http://www.acard.com/index.files/Page728.htm) [adapter.](http://www.acard.com/index.files/Page861.htm) </br>

i have an "Acme" SATA-SSD-to->IDE adapter, Generic IC, </br>
Startech sell [similar](https://www.startech.com/en-us/hdd/ide2sat2) with Marvell 88SA8052 IC </br>
The generic adapter, maximum speed on modern Computer is 100MB/s ATA100 </br>
i could Not reach 133MB/s using [891U3](https://www.youtube.com/watch?v=NKpzkbOS59Y) USB3.0-to->IDE "Generic" adapter, </br>
[Startech USB3SSATAIDE](https://www.startech.com/en-us/hdd/usb3ssataide) version </br>
P.D. Do Not use the 891U3 included PSU has +6vdc, some equipment will burn, </br>
older Blue version USB2.0-to->IDE had ~5.5vdc, 5.20 max. </br>
Moderm Boards don't have IDE, but there are PCI/PCIe IDE cards available and </br>
PCI to PCIe adapters, with different IC controllers. </br>
[891U3](http://motbsid.com/upload/file/891U3_OTB_Download.zip) [Drivers](http://motbsid.com/) are Not needed on Linux / Ubuntu 20.04.x LTS, Required on Win8.1x64 </br>

Fast SCSI-2 in theory can go up to 40 MB/s FullDuplex on 32-Bit [Zorro-3](https://en.wikipedia.org/wiki/Zorro_III) <= [USB2.0 Speeds](https://en.wikipedia.org/wiki/USB#USB_2.0) = 20MB/s One direction. </br>
SCSI-2 "50-pin" to SATA adapter [AEC-7732U](http://www.acard.com/index.files/Page728.htm) is hard to find, </br>
SCSI-3 "68-pin" to SATA adatper [AEC-7732](http://www.acard.com/index.files/Page861.htm) is very common in servers,</br> 
for Amiga 4000T internal SCSI-2 requires an additional adapter: </br>
SCSI-3 68-pins Male-to-> 50-Pin SCSI-2 Male, IF using Amiga SCSI-2 ribbon cable </br>
dont know if could fit directly to Amiga 4000T SCSI-2, to avoid the Ribbon cable & the Disk Module SCSI terminator + External HD50-pin SCSI-2, </br>

Zorro-3 SCSI adapters A4091 or similar maybe can be connected directly, No Ribbon, using AEC-7732 termination pins, </br>
or with a shorter ribbon with active termination. </br>
Original 4000T 50-pin Ribbon cable is too large & big, affects airflow. </br>

**Having both adapters to change the SSD from IDE to SCSI. </br>
Only requires Double Mouse click at boot, to enter Kickstart ROM Boot Menu. </br>

if want to experience how fast or slow..., </br>
install a modern Linux Ubuntu / Kubuntu 20.04 or 22.04 on a external USB3 SSD, </br>
connected to a USB2.0 port, on any PC, hit F11 at Boot. </br>

using Flash memory is slower: CF, SD & microSD cards vs. SSD </br>
microSD overheat very easy & enter in Thermal Throtling with sustained R/W. </br>

Slow-to->Fast: Flash, eMMC, mSATA, SSD, M.2 SATA, M.2 NVMe PCIe v3 v4 v5 </br>
Server: SAS U.2 U.3 </br>
Smartphone: UFS 1.0 -> 5.0 </br>

[Amiga Tool for SCSI SD Emulators](https://github.com/dlundqvist/toolbox) like [SCSI2SD-v6](https://www.scsi2sd.com/index.php?title=SCSI2SD) </br>

## Floppy drives
There are severa lists of [compatible Floppy drives for Amiga](https://jope.fi/drives/computolio/).[PDF](http://www.pitsch.de/stuff/amiga/Amiga%20Drive%20Compatibility.pdf).[web](https://gamesx.com/wiki/doku.php?id=amiga:amiga_floppy_drive_compatibility).[links](https://amigaalive.blogspot.com/p/hardware-using.html).[HxC](https://hxc2001.com/download/floppy_drive_emulator/support.htm) </br>
and modification tutorials to convert standard PC 1.44MB drives to 880k drives, </br>
most Amigas had SD 880k drives, but A4000 have HD 1.76MB. </br>
with Gotek USB floppy emulators or similar HxC ¿is real floppy necesary ? </br>
IF you have Original installer discs on floppy, probably yes. </br>

In the PC era, when floppy controllers were removed from boards, </br>
XP_install.iso required an USB1.1 Floppy drive </br>
Amigas are Pre-USB era, but today there are several USB cards for Amiga, some better than others. </br>

[EasyADF](https://www.easyadf.com/index.php?currency=USD) is a popular software for converting ADF files. </br>

## PowerSupply

4000D boards have a "custom Amiga power connector" </br>
4000T boards have an AT standard PSU connector "P8/P9 Black wires to center" </br>

Many stores sell an ATX to AT converter cable + Switch for Tower </br>
because Desktop case is smaller, replacing PSU is Not as common as Replacing Tower PSU. </br>

Seems Original 4000T PSU is a Monster vs. Desktop 4000D & -CR </br>
68% efficiency at Full load. </br>
4000D PSU has 2 models, maybe more: </br>
Yellow Label: [145w 5v 18A](https://youtube.com/watch?v=DBjQ_mVEn5I?t=734) = 62% </br>
Lite-On version: [151.6w 5v 20A](https://www.youtube.com/watch?v=Uxr7lIfIkkE&t=273s) 66% </br>
4000T PSU has 250w 5v 26A = 52% +8A </br>
4000-CR have a "Cost Reduced" PSU </br>

Newer PSU's have much better [80 Plus](https://en.wikipedia.org/wiki/80_Plus#Efficiency_level_certifications) Efficiency </br>
SFF & SFF-L Power Supplys are smaller vs. Standard ATX's PSU's. </br>
BUT... Older Machines were designed to require more Amps/Watts at 5v rail, and less at 12v, </br>
Newer machines are the opposite: require more Amps/Watts at 12v rail, and less at 5v. </br>

That means: </br>
Original Amiga 4000T PSU is "250watts total" but has 26 Amps for 5v rail "130w Limit" 52%. </br>
To replace with a Newer ATX PSU, requires a 850w-1000w PSU </br>
smaller PSU's don't have enough Watts at 5v rail. </br>

**Recommended:** </br>
Titanium, because efficiency lowers -4% to 90% when used at less or more than 50% load, </br>
[Corsair AX850](https://www.corsair.com/us/en/p/psu/cp-9020151-na/ax-series-ax850-850-watt-80-plus-titanium-certified-fully-modular-atx-psu-cp-9020151-na) has 20A, -6A short 11.8%, [AX1000](https://www.corsair.com/us/en/p/psu/cp-9020152-na/ax-series-ax1000-1000-watt-80-plus-titanium-certified-fully-modular-atx-psu-cp-9020152-na) has 25A, -1A short 12.5%. </br>
Silverstone [ST70F-TI](https://www.silverstonetek.com/en/product/info/power-supplies/ST70F-TI/) "700w" is 22A, -4A short on 5V rail. 15.7%  </br>
Silverstone [SX800-LTI](https://www.silverstonetek.com/en/product/info/power-supplies/SX800-LTI/) "800" SFF-L "Not-ATX size, smaller" is 15A, -11A shorter at 5v. 9.4% </br>
Silverstone [NJ700](https://www.silverstonetek.com/en/product/info/power-supplies/NJ700/) "700w fanless" is 20A, -6A short. 14.3% </br>
Silverstone [ST1100-TI](https://www.silverstonetek.com/en/product/info/power-supplies/ST1100-TI/) & [ST1300-TI](https://www.silverstonetek.com/en/product/info/power-supplies/ST1300-TI/) "1100w & 1300w" has same 22A at 5v, -4A short. 10% & 8.5% </br>
Seasonic [PRIME Titanium](https://seasonic.com/prime-titanium/) 650w 750w 850w has 20A each (15.4%, 13.3%, 11.7%) 1000w has 25A. 12.5% </br>
EVGA [850 T2](https://www.evga.com/products/product.aspx.pn=220-T2-0850-X1.html) has 20A, -6A short. 11.7% </br>
be quiet! [DARK POWER 14 850W](https://www.bequiet.com/en/powersupply/5790) has 24A, -2A short. 14.1% </br>

26A at 5v is the Theoretic Limit Requirement chosen by Amiga for the 4000T </br>
**¿does A4000T require all that power at 5v?** </br>

to fully answer that question requires testing under heavy load, </br>
with several DMM's that Send data to a PC with [UltraDMM](https://ultradmm.com/supported-meters) or similar. </br>
Tests: </br>
Long 3D rendering with different 060 CPU accelerator boars at 100MHz, </br>
measuring power consumption in all places: AC Wall & DC each rail. </br>
Emulating a CD32 & play all games from CD + joypads </br>
using different GPUs like ZZ9000 fully upgraded, Picaso IV, Picollo SD64 </br>
different sound cards like: AmiGUS, Toccata & others. </br>
using different SCSI Zorro boards, </br>
iBrowser with SSL & TCP-IP CPU emulation, several tabs open to consume all FastRAM. </br>
using RAM mods to 112MB, Zorro-3 Ram cards, etc.. </br> 

Using Real SCSI & IDE mechanical HDD's is pointless. </br>
SD, CF &/or SSD's can lower power consumption drastically. </br>
HDD's consume ~2A every spin-up. </br>
4x Mechanical HDD's spining-up at same time = ~8A at 12V. </br>
CD-ROM / DVD-ROM, depends on the brand. </br>
1x or 2x Floppy vs. Gotek or HxC ? </br>
Other Rare cards: </br>
Bridgeboards, PPC CPU boards. </br>
VideoToaster 4000 for people interested in Video Editing. </br> 

Using Solar Panel / Battery powered / Car-Atlernator: DC-ATX </br>
[HDPLEX 800w](https://hdplex.com//hdplex-800w-dc-atx-with-12v-63vdc-input.html) has 25A at 5V "Enough", </br>
but requires a Solar farm: </br>
8x >400w panels, >4x-8x 80A-60A MPPT solar chargers, >500A 24v Lead batteries, cables, connectors, </br>
Not a Plug'N Play sollution. </br>

800w model Works from 12v to 68v DC systems, but at 24v has peak eficiency. </br>
DC-ATX PSU skip DC-to-AC inverters, most have -10% loss, ATX-to-DC PSU 80 Plus, also has loss. </br>
Total loss is -20% with 80 Plus Titanium PSU's "Traditional method." </br>

DC-to-AC inverters fail often because Fan does Not spin at low loads, and bugs like heat. </br>
is recommended to use several small inverters in parallel vs. 1 large unit, </br>
& avoid AC-to-DC conversion when possible. </br>

Replacing the PSU is Not as easy. </br>
Optional there is a DIY [ATX2AT Smart Adapter](https://odysee.com/@root42:1/the-atx2at-retro-pc-saver-and-a-look:9) / Converter / Analyzer / Power Protection circuit. </br>
[1](https://www.youtube.com/watch?v=3eRXQ0c1YZg) - [2](https://www.youtube.com/watch?v=fPdMvPuDx2o) - [3](https://www.youtube.com/watch?v=dsv_vRrqlOI) </br>

Power consumption varies with each case, </br>
requires a community effort "All 4000 owners" to find the limits & Avg. values. </br>

## Stores List "Unverified"
https://shop.icomp.de/index.php/en/shop.html#filter=* </br>
https://amigawarp.eu/prod-category/warpedvision/ </br>
https://amigastore.eu/en/6-amiga-4000 </br>
https://www.amiga-shop.net/en/Amiga-Hardware/ </br>
https://amiga68k.com/ </br>
https://amigastore.com/ </br>
http://amiga-store.us/ </br>
https://amigastore.eu/ </br>
http://amiga-store.com/ </br>
https://wiki.icomp.de/wiki/Indivision </br>
https://amigakit.amiga.store/ </br>
https://shop.myamigashop.com/ </br>
https://myamigashop.com/ </br>
https://amigakit.com/ </br>
http://amikit.com/ </br>
https://www.amigakit.eu/ </br>
https://amigatronic.com/ </br>
https://www.retro32.com/ </br>
https://store.amigaofrochester.com/ </br>
https://www.ami64.com/ </br>
https://www.amigashop.org/index.php?language=en </br>
https://amigaofrochester.com/ </br>
https://www.retro8bitshop.com/ </br>
https://amigaonthelake.com/ </br>
https://www.retropassion.co.uk/ </br>
[RetroFletch](https://www.tindie.com/stores/retrofletch/items/) </br>
https://www.micromiga.com/ </br>
https://www.pureamiga.co.uk/ </br>
https://amigaspirit.com/ </br>
http://www.amiga-store.biz/ </br>
https://www.ami64.com/amiga-computers </br>
http://amiga.serveftp.net/inventory.xgi?curr=USD </br>

#### Hyperion Official Dealers List: </br>
https://www.hyperion-entertainment.com/index.php/where-to-buy/dealers </br>

### NEWS
https://www.lemonamiga.com/ </br>
https://amiga.kexperiments.com/ </br>

### OS4 "PPC" Real HW or AmigaForever Win-UAE QEMU emulation
http://amistore.net/ </br>
https://www.amigaos.net/content/72/supported-hardware </br>

https://www.retro-commodore.eu/ </br>
https://wiki.amiga.org/index.php/Amiga_Stores </br>

## WHDLoad
[WHDLoad](http://www.whdload.de/) is a tool that allows disk based games/sw/demos to be installed & run from the hard drive, </br>
even if were never designed to do so. </br>
Also fixes incompatibility issues between different kickstarts & Amiga models. </br>
a more advanced version of ReloKick ? </br>
Carrousel mode requires a Joypad with 2 select / start buttons. </br>
Workbench mode requires placing libraries in folders and Kickstart Rom 1.3 from A500 </br>

http://www.whdload.de/ </br>
https://eab.abime.net/showthread.php?t=38299 </br>
https://classicwb.abime.net/classicweb/instructionsp96.htm </br>

## HW Tests
There are several Diagnostic utilities, that does Not require Workbench, </br>
Boot Directly to Diagnostic, there are Floppy versions, and ROM versions. </br>

## CASE
A4000T is "AT compatible" in many ways, but is Not 100% ATX compatible... </br>
An Original Amiga A4000T case, has holes / cut-outs on the case, </br>
for the Ports Module: Serial, Parallel, Mouse, Joystick daugter board. </br>

but ports board does Not fit a modern ATX case back plate. </br>
Sollution is the project: [ATX Ports module](https://gitlab.com/amiga-projects/atx_ports_module).[amybay](https://www.amibay.com/threads/a4000t-bom-incl-parts-list.2447556/) </br>

## CPU Boards

Original A3630 & A3640 boards: </br>
The A3640 Rev3.1 has a small Bug on the silkscreen print, </br>
3 capacitors polarity is painted backwards, </br>
Replacing capacitors backwards in some cases, creating a short on the PCB. </br>
Sollution always check with a DMM the Negative polarity to GND before installing. </br>
A3640 can be "upgraded" to a 060 with a converter sadnwitch board PCB, but performance is 50% vs. modern 060 accelerator boards. </br>

Accelerators based on Software emulations like [Z3660](https://github.com/shanshe/Z3660) + FPGA board or [PiStorm32 based on Pi4B](https://github.com/michalsc/Emu68/releases/tag/nightly), or [Amibery](https://github.com/BlitterStudio/amiberry/releases) on Synthetic Benchmarks: </br>
[Amiga Sysinfo 4.x](https://sysinfo.d0.se/) & [xSysinfo](http://aminet.net/package/util/moni/xSysInfo) give very Large [Dhrystones](https://en.wikipedia.org/wiki/Dhrystone) "Integer Test" up to [1.5Million](https://www.youtube.com/watch?v=NDuVh-zOwdc&t=308s) Mflops: 1680, Mips: 1630 on Pi4B, [other](https://www.youtube.com/watch?v=0f8NKcNGm20&t=1856s) </br>
[Pi3A+](https://www.youtube.com/watch?v=wJ76kV0Pmzw&t=518s) </br>
[Pi3B+](https://www.youtube.com/watch?v=QaEZYFVqzcc&t=1196s) </br>
Some SW use more Floating point math [Whetsones](https://en.wikipedia.org/wiki/Whetstone_(benchmark)) like 3D CPU Rendering, </br>
68882 FPU even Integer benchmark is much slower. </br>
Mflops & Mips are equivalent to Wheatstones, Not Dhrystones. </br>
[3D Render Test](https://www.youtube.com/watch?v=yYZZ8_PfkGw&t=240s) </br>

Vampire V4+ FPGA gives 150k Dhry | [80 Mflops | 159 Mips](https://www.youtube.com/watch?v=5KnrTEJQJ5A&t=147s), [Standalone](https://www.youtube.com/watch?v=86uamW4c-dY&t=21s)  </br>

Real 68k 060 gives : 75K Dhrystones, [56 Mflops & 78 MIPS](https://www.youtube.com/watch?v=cgE1xg1xCZ0&t=2280s) at 100MHz BFG or [Z3660](https://www.youtube.com/watch?v=QFajUKxel1U&t=1068s), Cyberstorm at [80MHz](https://www.youtube.com/watch?v=nCpYvqkm4uQ&t=129s), TF at [62MHZ](https://www.youtube.com/watch?v=skU70bb-5ak&t=19s) Mflops: 50 MIPS: 92 Dhry: 88k, Cyber Mk2 at [50MHz](https://www.youtube.com/watch?v=njrPRXdweOE&t=510s) Dhry: 37K, Mflops: 28, Mips: 39 [Other same](https://www.youtube.com/watch?v=WYhhExBa1k0&t=222s) </br>
3D Render Test 060 at 100MHz: [14 sec](https://www.youtube.com/watch?v=QFajUKxel1U&t=1114s) </br>
Z3660 Emulated UAE JIT 040 100MHz: Dhry: 98K, [Mflops: 16, Mips: 102](https://www.youtube.com/watch?v=QFajUKxel1U&t=1144s) </br>
3D REnder test: [1min 4sec "64sec"](https://www.youtube.com/watch?v=QFajUKxel1U&t=1206s) </br>
[WARP 7060](https://amigawarp.eu/warp-7060-progress/) - [YT](https://www.youtube.com/watch?v=DBjQ_mVEn5I&t=1136s) xSysinfo, Not the same vs. old Sysinfo. </br>
[BFG9060 Rev 0.2b](https://gitlab.com/MHeinrichs/a4000-tk) </br>
[TF4060](https://alen.dreamhosters.com/terriblefire/tf4060-installation-and-instructions/) </br>
[Z3660](https://github.com/shanshe/Z3660) - [YT](https://www.youtube.com/watch?v=1ga2OOg1wIM&t=248s) </br>
[FPGA](https://www.youtube.com/watch?v=1ga2OOg1wIM&t=2567s) </br>
040 UAE JIT emu [100MHz](https://www.youtube.com/watch?v=1ga2OOg1wIM&t=2885s) </br>
128310 Dhry | 133.93 Mips | 16.76 Mflops </br>

Sysinfo [4.0](https://www.youtube.com/watch?v=1ga2OOg1wIM&t=6255s) </br>
129,677 Dhry | 135.36 Mips | 771.96 Mflops | 6.00 Chip </br>
Sysinfo [4.4](https://www.youtube.com/watch?v=1ga2OOg1wIM&t=6312s) </br>
126,xxx Dhry | 132.28 Mips | 16.51 Mflops | 2.12 Chip </br>

040.lib Real CPU 060 [50MHz](https://www.youtube.com/watch?v=1ga2OOg1wIM&t=2953s) </br> </br>
37,615 Dhry | 39.26 MIPS | Mflops N/A </br>
No FPU </br>
MMU = True </br>
040.lib [100MHz Real 060](https://www.youtube.com/watch?v=1ga2OOg1wIM?t=3080s) </br>
75,284 Dhry | 78.58 MIPS | Mflops N/A </br>

Dhrystones & Whetstone Not only measure Machine Integer & Floating performance, also compiler optimizations "cheating", </br>
depends how was [compiled](https://github.com/Keith-S-Thompson/dhrystone/tree/master) from [source](https://github.com/varigit/arm_benchmarks/blob/master/whetstone/whetstone.c).[1](https://www.netlib.org/benchmark/index.html).[2](https://www.netlib.org/benchmark/dhry-c).[3](https://www.netlib.org/benchmark/whetstone.c).[4](https://www.netlib.org/benchmark/whetstonec).[5](http://www.roylongbottom.org.uk/whets.c).[6](https://git.ti.com/cgit/apps/arm_benchmarks/plain/whetstone/whetstone.c) results may vary. </br>
[MIPS test](https://en.wikipedia.org/wiki/Whetstone_(benchmark)#The_first_1_MIPS_minicomputer:_VAX-11/780,_and_VAX_MIPS) was used by DEC to compare different Alpha machines PDP-11, VAX-11, 8800 vs. IBM System Mainframes. VUP for testing Only DEC machines. </br>
Mflops is closest to Wheastones on Sysinfo 4.x. "the most important test" but almost hidden. </br>

[3dob files](https://www.youtube.com/watch?v=2Hjm9l8Paxk&t=49s) </br>

## BOM DIY

[Bill.Of.Materials](https://docs.google.com/spreadsheets/d/1czsNg6O3RXiB12KduvjW-nOGRPwfiWtYTnK7Xi-feMI/edit?gid=0#gid=0).[amybay](https://www.amibay.com/threads/a4000t-rev-4-4-1-part-locators-if-you-need-the-links.120082/) </br>
Component Locator: </br>
[Main Board](https://locator.reamiga.info/locator.php?project=A4000T) </br>
[Main Board Site2](https://www.amiga4000tower.de/smf/pms/a4tlocator5.php) </br>
[Daughter Boards site1](https://locator.reamiga.info/locator.php?project=A4000T-DBs) </br>
[Daughter Boards site2](https://www.amiga4000tower.de/smf/pmsa/a4tlocator5a.php) </br>
[Site3](http://amigapcb.org/) </br>

[Schematics](https://web.archive.org/web/20241118204624/https://sites.google.com/site/tbtorro/) </br>
6 layer boards identical in functionality to the A4000T Rev 4 motherboard PCB </br>
[SCH Site2](https://www.amiga4000tower.de/smf/index.php?action=articles;sa=view;article=36) </br>
[Vector SCH](https://www.amigawiki.de/doku.php?id=en:service:schematics) </br>
[Revisions](https://www.amiga-stuff.com/hardware/amigaboards.html) </br>

[A4000T & A3640 GAL dumps](https://www.amigawiki.org/doku.php?id=en:parts:pld_download) </br>

## Programming 

for AmigaOS & Workbench | Amiga "DOS" & "Windows" </br>
there are different compilers for C, C++, Asembler & other languajes, </br>
Amiga Assembler compiler, </br>
Lattice C was advertized as a Cross-Compiler + Native Compiler </br>
latest Native version for Amiga was v5.x </br>
some Developers used Faster machines like IBM System/xx mainframes "room size" MVS / Miniframes "refrigerator size" VMS, </br>
DEC PDP-11 & VAX-11, VAX-8800 </br>
to compile Amiga software, some machines were runing upto 300MHz while Amiga 1000 & 500 were 8MHz. </br>
similar did Microsoft when designing DOS & Windows with Emulated / Virtualized x86 </br>
using faster machines "Server" to compile software for Consumer / Home / Office machines, </br> 
running emulations/VM's is still a common practice. </br>
Most Notorious modern example is Windows8.1 Update, that works Ok on VirtualBox 6.x, </br>
but does Not update on a Real X58 Machine, unless 3 Service Packs are manually downloaded & installed. </br>

Apollo-Core has [Programming Tutorials](http://www.apollo-core.com/index.htm?page=coding&tl=1) for their Vampire V4 68K 080 CPU & SuperAGA FPGA. </br>

Lattice C was purchased by Microsoft, Renamed Microsoft C Compiler 1.0 & 2.0 after version 3 code was re-written, Unknown if v3 Cross-compile. </br>
Other Native 68k compilers for Amiga: Aztek C, SBS </br>
posix Linux gcc tools port to Amiga called GeekGadgets v1 v1.5 v2. </br>
Amiga Developer CD v1.1 v2.1 </br>
Devpac for Amiga </br>
Smaller / independent developers without access to University MainFrames MVS/VMS had to compile Native. </br>

**Modern "IDE":** </br>
2 methods: </br>
VScode [Extension method](https://www.youtube.com/watch?v=IpuhKWG3vTY&t=243s) with 68k cli compilers... </br>
[Stand Alone:](https://www.youtube.com/watch?v=usfLiWsouCI&list=PLp_QNRIYljFrHmrrTYCyWQeJDNuGh3ibo) Custom script to emulate Extension in stand alone. </br>
[DutchRetroGuy 68k src code](https://github.com/DutchRetroGuy/AmigaCoding) </br>

https://github.com/prb28/vscode-amiga-assembly </br>
https://marketplace.visualstudio.com/items?itemName=prb28.amiga-assembly </br>

NDK </br>
[Visual Studio Code:](https://code.visualstudio.com/)  </br>
[Amiga NDK 3.9:](https://os.amigaworld.de/index.php?lang=en&page=12) </br>
Licensed Amiga [Kickstart ROMs](https://www.amigaforever.com/):  </br>
Open source [AROS](http://www.aros.org/) Kickstart ROMS:  </br>

Alternative to VSCode & Extension: </br>
[Stand-Alone](https://www.chibiakumas.com/68000/platform.php#LessonP6) Method "chibiakumas" </br>
Bitplane </br>
[68K DevTools](https://www.chibiakumas.com/68000/68000DevTools.php) </br>
[chibiakumas demo src 68k code](https://www.chibiakumas.com/68000/sources.7z) </br>


### Examples: 

[OutRun (1986)](https://en.wikipedia.org/wiki/OutRun) 2025 Remake for AMIGA 1200 / 4000 AGA Chipset: </br>
[Part1](https://www.youtube.com/watch?v=5PpR-Dm3-nU), [Part2](https://www.youtube.com/watch?v=I-QAhxMhb5Q) & [Updates](https://www.youtube.com/@reassembler68k/search?query=OUTRUN%20amiga) -> [Blog & Source Files](https://reassembler68k.itch.io/outrun-amiga-edition/devlog/1029155/the-making-of-outrun-chapter-1-the-long-road) </br>
[Original ROM's](https://www.myabandonware.com/game/outrun-q6#download) </br>
[MAME C++ SRC](https://github.com/mamedev/mame/blob/master/src/mame/sega/segaorun.cpp) </br>

Similar: 
[Power Drift (1988)](https://en.wikipedia.org/wiki/Power_Drift) </br>
[Original ROM's](https://www.myabandonware.com/game/power-drift-ze#download) </br>

[Sonic The Hedgehog](https://reassembler68k.itch.io/) "Sega Megadrive port" </br>
[Getting Started: Amiga vs. Megadrive](https://www.youtube.com/watch?v=Xb94oUw7_K4&t=59s) </br>
[Animated Tiles SSCAN2 Register](https://www.youtube.com/watch?v=k6ROHHcF2rU) </br>
[Scrolling on the Megadrive vs. Amiga](https://www.youtube.com/watch?v=oqCsvRJgxVI) </br>
[Music](https://www.youtube.com/watch?v=E4dZzJFroAY) </br>
[Megadrive Sprites vs. The Blitter](https://www.youtube.com/watch?v=JGKqkJwv2P8) </br>
[Core Components Partially Playable](https://www.youtube.com/watch?v=nWqK44j0Zps) </br>
[New Demo](https://www.youtube.com/watch?v=Ug0m9HqsMWI&t=15s) </br>
[Amiga Optimizations](https://www.youtube.com/watch?v=h6PmkcNxu2U) </br>
[Physics & Collisions on 7MHz No FPU](https://www.youtube.com/watch?v=6H3XGKVsizs) </br>
[Sonic Hidden Recoding mode for Demo Scenes](https://www.youtube.com/watch?v=0O-Z4B6vCNc) </br>
[Music + Sound FX on 4cg vs. Megadrive 9 audio ch](https://www.youtube.com/watch?v=i6cRy8RoZsk) </br>

## Mouse & Joystick DB9
The Original Amiga "Tank Mouse", had different revisions 1351, 1352 & No name. </br>
Made in Japan and Malaysia, </br>
some claim some were "analog" and others "digital", but the reality, is that  </br>
all are "almost the same design" with minor changes </br>
Oiginal buttons were a "DIY" metalic dome that made contact with the PCB "Nice click sound but short life". </br>
"DIY" push switches were replaced with different standard mini & micro-switches. </br>
The circuit design is "the same" based on a Quad comparator. </br>
Early Designs had IR LEDs that Drift with Age / Time / Use & Temperature </br>
the original pull-down resistors for the output of the IR Receiver LED were calculated too low. </br>
Resistor values should be near 880K-1K ohm. </br>
Newer designs 1352 & No name, made physical changes to the mouse ball door, </br>
older had a vertical snap on design, later had a rotary design. </br>

with a few modifications, all revisions with different countries of origin, should work "the same" </br>
maybe C64 requires a different DB9 voltage vs. Amiga </br>

There are [Modern / New Recreations](https://tank-mouse.com/) also DIY Resin 3D Print models. </br>
IF you like Original Tank mouse model / design. </br>
Amiga & other 3rd party manufacturers released compatible models, depends on the pin-out of the DB9 connector. </br>
AtariST "Tank Mouse" bottom plastic part was "very similar" to Early Amiga "Tank Mouse" bottom plastic part, </br>
PCB circuit also similar, but has a different manufacturer. </br>
To recreate that PCB design is very simple, </br>
the only problem would be the Giant Metallic Ball Bearing covered in micro-rugerized rubber. </br> 
similar to PlayStation5 controllers, have micro PlayStation Logo /\ [_] (O) texture on the plastic handles. </br>
Some Chinese Balls that sound like "Triangles inside" could work, but size could be different, </br>
weight does Not seem a Solid Metallic / Iron / Steinless Steel Ball Bearing. </br> 

There were other Mouse Designs, but Tank Mouse was the most common. </br>

### Install Guide
https://lyonsden.net/installing-amiga-os-3-1-4-part-3-installing-workbench-3-1-4/ </br>

## Issues
1. Backward Conmpatibility with older Games / Software designed for Kickstart 1.3 & 68K 000 CPU's </br>
Solved by ReLoKick &/or WHDLoad </br>
2. [Capacitor Plague](https://en.wikipedia.org/wiki/Capacitor_plague) some Serials / Production Years. </br>
3. Connecting Short & Long Cables wrong / backwards, "look" exactly the same, same # of pins. </br>
Kills several Chips on the Board = Expensive Repair [Part1](https://www.youtube.com/watch?v=a5wP1dt8bI8) & [Part2](https://www.youtube.com/watch?v=mDoHrINc-LA). </br>
4. Some Amiga 4000T have issues with PicasoIV Zorro-3 card "Scrolling artifacts at boot / when heats-up" </br>
some claim the problem is: </br>
Zorro-3 bus passive termination, others a PSU noise problem in 5v rail, </br>
others bad capacitors, others too small capacitors </br>
others lack of heatsinks on all the IC's / airflow </br>
others the Zorro-3 video slot, cold solder joint </br>
others signal pcb traces are too long, </br>
others: all the above. </br>

Vintage HW is Not a 100% problem free. </br>
the problem is equal in New recreation boards & Old / Original boards in good condition. </br>
because older boards were routed not following New techniques for High Speed signals discovered years/decades later. </br>
Old boards were routed using the traditional method of Vertical traces Front pcb / Horizontal traces Back pcb "Matrix". </br>
people that recreated Amiga 4000 boards say boards are 6-layer. </br>
Recreation boards are an exact replica of the old boards, some spin-off's solve some issues, but Not all. </br>

**Sollution:** </br>
Matze the Developer of [BFG9060](https://gitlab.com/MHeinrichs/a4000-tk) & [other](https://gitlab.com/tkurbad/amiga-hardware-info) projects for Amiga, has created a "Bus Terminator" in [a1k.org](https://www.a1k.org/forum/index.php?threads/85342/) forum </br>
similar to SCSI-2 Active Terminator, but instead of 2.85vdc is 3.3vdc, and 220 ohms instead of 330 ohms. </br>
Amiga 4000T has 3.3v logic & 5v logic, SCSI-2 only has SCSI-2 signals. </br>
Active termination avoids signal reflections, crosstalk interference. </br>

Can Only be installed on 6x Resistor Array Networks: 10x pins each, **Not All** </br> 
Careful with Photo on [2nd page](https://www.a1k.org/forum/index.php?threads/85342/page-2) that angle looks like all ResNet were changed. </br>
**Change Only:** </br>
RP752A/B/C/D/E/F = 8x330/470 (8X10) </br>
Original Resistor Networks are Not Isolated, are Voltage Dividers. </br>
other Resistor Networks are Pull-up resistors. </br>
[ReAmiga parts Locator](https://locator.reamiga.info/locator.php?project=A4000T) </br>
[A4TK Locator](https://www.amiga4000tower.de/smf/pms/a4tlocator5.php) </br>
[AmigaPCB.org](https://www.amigapcb.org/) </br>

5. Zorro-3 Video cards like [X-Pert / ProDev Merlin](https://amiga.resource.cx/exp/merlin) based on [Tseng ET4000](https://theretroweb.com/?query=Tseng+Labs+ET4000) IC also has problems, unless modified. </br>
Merlin video cards were Not 100% Zorro-3 compliant, requires mods. </br>
Picasso IV Rev1.2 are 100% Zorro-3 compliant, but also has problems, </br>
because Amiga 4000T Board was Not 100% High-Speed PCB design compliant. </br>
Thats why also requires the Zorro-3 Active Bus Termination Mod. </br>
6. CPU Board A3640 Rev 3.1 has silkscreen printed wrong, capacitors with polarity wrong. </br>
7. CPU board Rev 3.0 has an Outdated GAL chip. </br>
8. Replacing Original Lattice GAL chips 22V10-6 & -7 with modern Atmel GAL chips ATF22V10C-10 & -15 has issues </br> 
Atmel chips have pin-keeper circuits that influence the signal, particularly if there are a lot of inputs hanging off an output signal, like in the case of DOE and MTCR. There are also subtle differences in pin-to-pin propagation delay (possibly other differences) according to [ReA4091](https://github.com/A4091/a4091-logic). </br>
Some recommend Atmel ATF750 & ATF2500C, but requires an [DataMan](https://uk.dataman.com/pages/eprom-programmer) programmer. </br>

### LightWave3D RTG (2026) Update patch

[YT Tutorial](https://www.youtube.com/watch?v=6VczEkiasno&t=285s) </br>
[News](https://amigatronics.com/2026/08/29/lightwavertg-el-iconico-lightwave-nativo-rtg-gracias-a-tolkien-y-kikems-amigawave/) </br>
[Forum Download for 68K & PPC](https://eab.abime.net/showthread.php?t=123609) </br>
[What's New Trailer](https://www.youtube.com/watch?v=_Sd1VX6as00) </br>

### ROMs Ported

[Sonic The Hedgehog | Sega Megadrive](https://reassembler68k.itch.io/aonic) - [Install Tutorial](https://www.youtube.com/watch?v=B3htbBw-zlg) </br>
[Amiga Game Selector](https://ko-fi.com/amigagameselector) </br>
[Amiga Vault](https://amigachristmastree.ultimateamiga.com/Halloween.html) </br>

[COMMANDO](https://jotd666.itch.io/commando) </br>
There is a series of videos on YT about: </br>
Mixing C64 Music + Arcade Graphics </br>
C64 SID synth, to replace the sound of the Real Arcade Machine. </br>
[C64](https://www.myabandonware.com/game/commando-5l#download) music was better vs. Arcade. </br>
[part1](https://www.youtube.com/watch?v=ewyzM-H286U&t=98s) - [part2](https://www.youtube.com/watch?v=1YWe811rehU&t=72s) </br>
[Arcade SCH & SM](https://archive.org/search?tab=all&query=data+east+instruction+manual+commando) </br>

Amiga Port sounds interesting. </br>

[Double Dragon](https://jotd666.itch.io/double-dragon) </br>
[Bad Dudes vs Dragonninja](https://jotd666.itch.io/bad-dudes-vs-dragonninja) </br>
[Gyruss](https://jotd666.itch.io/gyruss) </br>
Gyrus is also an interesting case, bacause Original Arcade had 5 Yamaha Synths hard panned: </br>
2x Left 1x Center & 2x Right </br>
Emulating the Music is complicated. </br>

Amiga port needs much more work in the Music. </br>

[Donkey Kong 500](https://jotd666.itch.io/donkey-kong-500) </br>
[Tetris 1200 "AGA"](https://jotd666.itch.io/tetris1200) </br>
[Bagman 500](https://jotd666.itch.io/bagman500) </br>
[SuperBagman 500](https://jotd666.itch.io/superbagman500) </br>
[SuperCars II "AGA"](https://jotd666.itch.io/supercars-2-aga) </br>

https://robsmith-dev.itch.io/ </br>
Quake for [68060 without FPU](https://aminet.net/package/game/shoot/tfquake) - [68LC060](https://www.youtube.com/watch?v=9xGHXUM0CwQ) </br>

**How [CopyLock](https://www.youtube.com/watch?v=af1C7RyPwN0) Floppy Protection Worked / Fooled X-Copy**
