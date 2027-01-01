# Track Awesome Gbdev Updates Daily

A curated list of Game Boy development resources such as tools, docs, emulators, related projects and open-source ROMs.

[🏠 Home](/README.md) · [🔍 Search](https://www.trackawesomelist.com/search/) · [🔥 Feed](https://www.trackawesomelist.com/gbdev/awesome-gbdev/rss.xml) · [📮 Subscribe](https://trackawesomelist.us17.list-manage.com/subscribe?u=d2f0117aa829c83a63ec63c2f&id=36a103854c) · [❤️  Sponsor](https://github.com/sponsors/theowenyoung) · [😺 gbdev/awesome-gbdev](https://github.com/gbdev/awesome-gbdev) · ⭐ 4.6K · 🏷️ Gaming

[ Daily / [Weekly](/content/gbdev/awesome-gbdev/week/README.md) / [Overview](/content/gbdev/awesome-gbdev/readme/README.md) ]

## [Jan 01, 2027](/content/2027/01/01/README.md)

### Emulator Development / Misc

*   [Building a Game Boy emulator in JavaScript](https://imrannazar.com/GameBoy-Emulation-in-JavaScript) - Step by step tutorial.

### Tools / Graphics utilities

*   [Pixelorama (⭐12k)](https://github.com/Orama-Interactive/Pixelorama) - Free and open-source pixel art editor with indexed palettes and tilemap support, useful for Game Boy graphics.

### Tools / Music drivers and trackers

*   [Blargg's Audio Libraries](http://www.slack.net/~ant/libs/audio.html) - Audio libraries written in C++, including some relevant to the Game Boy (Game\_Music\_Emu, Gb\_Snd\_Emu, and Blip\_Buffer).

### Demos / Syntax highlighting packages

*   [pouët.net](https://www.pouet.net/prodlist.php?platform\[]=Gameboy\&platform\[]=Gameboy+Color\&page=1) - An archive of software demos for many systems, including the Game Boy and Game Boy Color.

## [Dec 18, 2026](/content/2026/12/18/README.md)

### Tools / Music drivers and trackers

*   [Furnace (⭐4k)](https://github.com/tildearrow/furnace) - Multi-System tracker with Game Boy support (VGM Output, Requires an external driver).

## [Dec 11, 2026](/content/2026/12/11/README.md)

### Tools / Development tools

*   [GB ROM layout explorer](https://codeberg.org/ISSOtm/gb-rom-layout-explorer) - A Rust program that lets you explore your RGBDS ROM's layout interactively.
*   [rgbenv (⭐12)](https://github.com/gbdev/rgbenv) - A version manager for RGBDS. Lets you switch between multiple versions of RGBDS to suit different projects.
*   [rgbobj (⭐7)](https://github.com/gbdev/rgbobj) - A Rust program that allows examining RGBDS object files ("RGB objects") in a human-friendly manner.

## [Dec 08, 2026](/content/2026/12/08/README.md)

### Assemblers / Misc

*   [vasm](https://sun.hasenbraten.de/vasm/) - A portable and retargetable assembler, with source code [available by email](https://sun.hasenbraten.de/vasm/index.php?view=srcrel).

### Compilers / Misc

*   [Z88DK (⭐1.2k)](https://github.com/z88dk/z88dk) - A development kit (C compiler, assembler, linker, libraries) for Z80 family machines including the Game Boy SM83.

### Emulators / Experimental/Proof of Concepts

*   [bsnes (⭐2k)](https://github.com/bsnes-emu/bsnes) - A multi-platform emulator Super Nintendo (Super Famicom) emulator with true Super Game Boy emulation (using the SameBoy core).
*   [higan (⭐1.4k)](https://github.com/higan-emu/higan) - A multi-system emulator that includes proper Super Game Boy emulation.

## [Oct 17, 2026](/content/2026/10/17/README.md)

### Compilers / Misc

*   [LLVM-Z80 (⭐88)](https://github.com/llvm-z80/llvm-z80) † - A fork of LLVM with a backend for the Game Boy CPU (SM83), supporting the latest C standards and LLVM’s excellent optimizations.

### ASM / Boilerplates and libraries

*   [gb-vwf](https://codeberg.org/ISSOtm/gb-vwf) - Library to print variable-width text, comes with a demo.
*   [gb-boilerplate](https://codeberg.org/ISSOtm/gb-boilerplate) - A template for starting Game Boy projects, providing a Makefile for infrastructure.
*   [gb-starter-kit](https://codeberg.org/ISSOtm/gb-starter-kit) - An expansion on the above, including base library code as well to get started faster.
*   [rgbds-structs](https://codeberg.org/ISSOtm/rgbds-structs) - A macro pack that provides struct-like functionality.
*   [rgbds-arrays (⭐1)](https://github.com/Rangi42/rgbds-arrays) - A macro pack that provides array-like functionality.
*   [regex.inc (⭐4)](https://github.com/evie-calico/regex.inc) - A regular expression parser in assembly macros.

### ASM / Syntax highlighting packages

*   [gbz80-highlight](https://codeberg.org/ISSOtm/gbz80-highlight) - Notepad+- and gedit syntax highlighting files for RGBDS assembly.
*   [Aevilia](https://codeberg.org/ISSOtm/Aevilia-GB)

### Demos / Syntax highlighting packages

*   [Game Boy Demospotting](https://privat.bahnhof.se/wb800787/gb/) - An archive of Game Boy software demos made from 1996 to 2020.

## [Oct 16, 2026](/content/2026/10/16/README.md)

### Tools / Graphics utilities

*   [Tessarium](https://joelj.itch.io/tessarium) ‡ - Tile-first pixel art level editor with linked tile editing, shared tilesets, and live unique tile and colours-per-tile budget checks for Game Boy and Game Boy Color backgrounds.

## [Oct 14, 2026](/content/2026/10/14/README.md)

### Blog posts / Syntax highlighting packages

*   [DOTs for GBC](https://www.gmiller.net/2019/04/dots-for-gameboy-color/) - Making of a Game Boy Color port of the Dots game in C with GBDK, from code to a physical cartridge with box art. Includes the source code and a one-hour development commentary video.
*   Making a Game Boy game in 2017: A "Sheep It Up!" Post-Mortem ([part 1](https://www.gamedeveloper.com/programming/making-a-game-boy-game-in-2017-a-quot-sheep-it-up-quot-post-mortem-part-1-2-), [part 2](https://www.gamedeveloper.com/programming/making-a-game-boy-game-in-2017-a-quot-sheep-it-up-quot-post-mortem-part-2-2-))

### Reverse Engineering / Syntax highlighting packages

*   [Super Mario Land 2 - Memory Exploration](https://www.youtube.com/watch?v=FPzuYWbnln4) - Video by Retro Game Mechanics Explained on how the game stores levels in memory, and what happens when Mario goes out of bounds.

## [Oct 13, 2026](/content/2026/10/13/README.md)

### Emulator Development / Misc

*   [DraconicGB: Creating a Game Boy Emulator](https://openaccess.uoc.edu/bitstream/10609/115466/6/dsbartomeuTFG0620mem%C3%B2ria.pdf) - Bachelor's thesis (UOC, 2020) documenting the research, architecture and C++ implementation of a Game Boy emulator, with an overview of the hardware and of existing emulators.

## [Jun 09, 2026](/content/2026/06/09/README.md)

### Game Boy Color / Opcodes

*   [Colorization palettes in the BIOS](https://forums.nesdev.org/viewtopic.php?p=114388#p114388)

### Related projects / Syntax highlighting packages

*   [Dumping the Super Game Boy Boot ROM](https://www.its.caltech.edu/~costis/sgb_hack/)

## [Jun 01, 2026](/content/2026/06/01/README.md)

### C / Syntax highlighting packages

*   [totp-gb (⭐33)](https://github.com/dmang-dev/totp-gb) - TOTP (RFC 6238) two-factor authenticator with SGB border, GBC palettes and an MBC3 RTC clock.

## [Feb 08, 2026](/content/2026/02/08/README.md)

### Game Disassemblies / Syntax highlighting packages

*   [Final Fantasy Adventure](https://daid.github.io/FFA-Disassembly/)

## [Dec 17, 2025](/content/2025/12/17/README.md)

### Related projects / Syntax highlighting packages

*   [visual-sm83](https://iceboy.a-singer.de/visual6502/expert-sm83.html) - A visual transistor level simulation of the Game Boy CPU core in JavaScript, running in a browser.

## [Nov 24, 2025](/content/2025/11/24/README.md)

### ASM / Music drivers and trackers

*   **[gb asm tutorial](https://gbdev.io/gb-asm-tutorial)** - Step by step tutorial, building several ROMs to accompany its explanations.

### ASM / Sources

*   [dev'rs ASM section](https://web.archive.org/web/20250329180046/http://www.devrs.com/gb/asmcode.php) - A lot of working demos and sources.

### Related projects / Syntax highlighting packages

*   [sm83-render (⭐1)](https://github.com/msinger/sm83-render) - A 3D model of the Game Boy CPU layout in Blender.

## [May 02, 2025](/content/2025/05/02/README.md)

### Game Disassemblies / Syntax highlighting packages

*   [The Jungle Book (⭐6)](https://github.com/not-chciken/jungle-book-gb-disassembly)

## [Apr 07, 2025](/content/2025/04/07/README.md)

### C / Syntax highlighting packages

*   [Larold's Retro Gameyard](https://laroldsretrogameyard.com/category/tutorials/gb/) - A collection of detailed GBDK-2020 based tutorials.

## [Dec 24, 2024](/content/2024/12/24/README.md)

### Tools / Music drivers and trackers

*   [DevSoundX (⭐12)](https://github.com/DevEd2/DevSoundX) - Sound driver embeddable in homebrews which supports pulse width manipulation, arpeggios, and multiple waveforms.

## [Dec 08, 2024](/content/2024/12/08/README.md)

### Compilers / Experimental/Proof of Concepts

*   [Rust-GB (⭐363)](https://github.com/zlfn/rust-gb) - A toolchain and SDK that enable the development of GB ROMs using Rust.

### ASM / Timings

*   [Mode3 Sprite Timing](https://old.reddit.com/r/EmuDev/comments/59pawp/gb_mode3_sprite_timing/)

## [Nov 21, 2024](/content/2024/11/21/README.md)

### Tools / Graphics utilities

*   [GB-convert (⭐0)](https://github.com/gb-archive/gb-convert) - Game Boy tile conversion and map editor tool (converts to assembly).

### ASM / Syntax highlighting packages

*   [exeman (⭐0)](https://github.com/gb-archive/exeman)

## [Nov 13, 2024](/content/2024/11/13/README.md)

### C / Syntax highlighting packages

*   [Just another simple tutorial](http://web.archive.org/web/20230327070526/http://pastebin.com/gzT47MPJ)

## [Nov 29, 2023](/content/2023/11/29/README.md)

### Emulator Development / Misc

*   [Emulation of Nintendo Game Boy (⭐5.3k)](https://github.com/Baekalfen/PyBoy/blob/master/extras/PyBoy.pdf) - Overview of the Game Boy hardware with the perspective of building an emulator.

## [Sep 01, 2023](/content/2023/09/01/README.md)

### Hardware / Opcodes

*   [fruttenboel](https://web.archive.org/web/20220628023315/https://verhoeven272.nl/fruttenboel/Gameboy/index.html) - Page with loads of information on the hardware, custom boards to interface with the console and other related projects.

### Compilers / Experimental/Proof of Concepts

*   [RGBDS-Live](https://gbdev.io/rgbds-live) - In-browser coding environment to try out RGBDS.

### C / Syntax highlighting packages

*   [Super JetPak DX](https://asobitech.itch.io/super-jetpak-dx)

## [May 29, 2023](/content/2023/05/29/README.md)

### Tools / Development tools

*   [opcode\_count (⭐2)](https://github.com/rondnelson99/opcode_count) - Generates statistics on which CPU instructions are run the most often using Python and Emulicious.

## [Apr 12, 2023](/content/2023/04/12/README.md)

### Tools / Development tools

*   [GBExtended](https://www.tensi.eu/thomas/programming/utilities/gbx_library/gbx_library.html) - C library extending gbdk.

### C / Syntax highlighting packages

*   [loderunner](https://www.tensi.eu/thomas/programming/games/loderunner/loderunner.html)

## [Jan 13, 2023](/content/2023/01/13/README.md)

### Game Boy Color / Opcodes

*   [Boot ROM Disassembly](https://gist.github.com/drhelius/6063265)
*   [GBC Hicolour notes](https://romhack.github.io/doc/gbcHiColour/) - A technical note regarding Hicolour mode trick for Game Boy Color and its realization in the GBC game “Crystalis”.

## [Dec 18, 2022](/content/2022/12/18/README.md)

### Emulator Development / Misc

*   [Game Boy Doctor (⭐298)](https://github.com/robert/gameboy-doctor) - A command line tool for comparing logs from your emulator to those from a known-correct one. Useful for line-by-line debugging of Blargg's test ROMs.

### Tools / Development tools

*   [evscript (⭐16)](https://github.com/eievui5/evscript) - A scripting language for the Game Boy, useful for enemy AI, dialogue, animations, and coroutines.
*   [evunit (⭐21)](https://github.com/eievui5/evunit) - A unit testing program for assembly code.

## [Nov 16, 2022](/content/2022/11/16/README.md)

### Hardware / Opcodes

*   [dmg-schematics (⭐57)](https://github.com/msinger/dmg-schematics) - Schematics and annotated overlay for the DMG-CPU B chip, extracted from die photos, made with KiCad. Also contains Electric VLSI library with layouts for some of the cells and memories.

## [Nov 08, 2022](/content/2022/11/08/README.md)

### Emulators / Experimental/Proof of Concepts

*   [Gambatte (⭐9)](https://github.com/gb-archive/gambatte) - Cross-platform and accurate emulator.

### Tools / Music drivers and trackers

*   [GBSoundSystem (⭐20)](https://github.com/gbdev/GBSoundSystem) - A modernized audio driver for GameBoy Tracker (aka the Paragon 5 music player).

## [Aug 10, 2022](/content/2022/08/10/README.md)

### Cartridges / Opcodes

*   [GB Flash Cartridges for Sale](https://bbbbbr.github.io/GameBoy-Flash-Carts/) - A List of available, ready-made Game Boy Flash Cartridges.

## [Jun 03, 2022](/content/2022/06/03/README.md)

### Documentation

*   [Game Boy Architecture: A Practical Analysis](https://www.copetti.org/writings/consoles/game-boy/) - by Rodrigo Copetti.

## [May 10, 2022](/content/2022/05/10/README.md)

### Documentation / Opcodes

*   [RGBDS opcodes reference](https://rgbds.gbdev.io/docs/gbz80.7) - A reference of all instructions, including short descriptions, cycle and byte counts, and explanations of flag modifications.

## [Mar 09, 2022](/content/2022/03/09/README.md)

### Homebrews / Syntax highlighting packages

*   [Homebrew Hub](https://hh.gbdev.io) - A community-led attempt to collect, archive and preserve every unlicensed and homebrew game released for Game Boy. Entries are playable online.

### Reverse Engineering / Syntax highlighting packages

*   [DMA hijacking](https://gbdev.io/guides/dma_hijacking) - A simple technique that allows you to run custom code in most GB/SGB/CGB games, provided you have an ACE exploit.

## [Nov 17, 2021](/content/2021/11/17/README.md)

### Tools / Music drivers and trackers

*   [CBT-FX (⭐36)](https://github.com/datguywitha3ds/CBT-FX) - A GBDK-2020 sound effect driver compatible with FX-Hammer sound effects.

## [Oct 31, 2021](/content/2021/10/31/README.md)

### C / Syntax highlighting packages

*   [Game Boy home of Flavor](https://web.archive.org/web/20210427064949/www.personal.triticom.com/~erm/GameBoy/) - Some full games and sources.

## [Sep 18, 2021](/content/2021/09/18/README.md)

### ASM / Sources

*   [DeadCScroll (⭐33)](https://github.com/gb-archive/DeadCScroll) - A detailed tutorial on how to make the screen wobble, among other "raster effects"

## [Sep 01, 2021](/content/2021/09/01/README.md)

### C / Syntax highlighting packages

*   [Novascape](https://web.archive.org/web/20171002042716/http://ludumdare.com/compo/ludum-dare-34/?action=preview\&uid=6823)
*   [Burly Bear vs. The Mean Foxes](http://sebastianmihai.com/gameboy-burly-bear.html) ([GBC](http://sebastianmihai.com/gameboy-color-burly-bear.html) port)

## [Jul 26, 2021](/content/2021/07/26/README.md)

### ASM / Syntax highlighting packages

*   [Death Planet](https://makrill.itch.io/death-planet)
*   [Quartet](https://makrill.itch.io/quartet) - Puzzle game for the Game Boy (Color) and Super Game Boy.
*   [Dangan](https://snorpung.itch.io/dangan-gb)

### C / Syntax highlighting packages

*   [Super Princess' 2092 Exodus (⭐30)](https://github.com/Zal0/gbjam2016) - ([ZGB engine (⭐797)](https://github.com/Zal0/ZGB/)).
*   [Tobu Tobu Girl Deluxe (⭐105)](https://github.com/SimonLarsen/tobutobugirl-dx) - An arcade platformer for the Game Boy (Color).
*   [Black Castle](https://gbdev.gg8.se/forums/viewtopic.php?id=743) - Side scrolling platformer for the Game Boy ([itch.io](https://user0x7f.itch.io/black-castle)).
*   [Genesis](https://gbdev.gg8.se/forums/viewtopic.php?id=674) - Shmup for the Game Boy ([itch.io](https://user0x7f.itch.io/genesis)).
*   [Indestructo Tank!](https://antonylavelle.itch.io/indestructotank-gb)
*   [Powa!](https://aiguanachein.itch.io/powa) - Side scrolling platformer for the Game Boy (Color)  ([ZGB engine (⭐797)](https://github.com/Zal0/ZGB/)).
*   [Cavern](https://thegreatgallus.itch.io/cavern-mvm-9) - ([ZGB engine (⭐797)](https://github.com/Zal0/ZGB/)).
*   [Mona and the Witch's Hat Deluxe](https://ctneptune.itch.io/mona-and-the-witchs-hat-dx) - ([ZGB engine (⭐797)](https://github.com/Zal0/ZGB/)).
*   [The Bouncing Ball](https://gamejolt.com/games/the-bouncing-ball-gb/86699)
*   [DMG Deals Damage](https://drludos.itch.io/dmg-deals-damage)

### GB Studio / Syntax highlighting packages

*   [Soul Void](https://kadabura.itch.io/soul-void) - Interactive horror fiction.
*   [Deadeus](https://izma.itch.io/deadeus)
*   [SUPER IMPOSTOR BROS.](https://lumpytouch.itch.io/super-impostor-bros)

## [Jul 22, 2021](/content/2021/07/22/README.md)

### ASM / Music drivers and trackers

*   [OAM DMA tutorial](https://gbdev.gg8.se/wiki/articles/OAM_DMA_tutorial) - Example of how to use OAM DMA in assembly.

### ASM / Boilerplates and libraries

*   [gb-template (⭐4)](https://github.com/gb-archive/gb-template) - A template with basic functions such as joypad input, DMA transfers, and map/tile data loading.

### ASM / Syntax highlighting packages

*   [PlantBoy (⭐1)](https://github.com/gb-archive/plantboy)

## [Jun 20, 2021](/content/2021/06/20/README.md)

### Compilers / Misc

*   [GBDK (⭐2.4k)](https://github.com/gbdk-2020/gbdk-2020/) - Maintained and modernized GBDK (Game Boy Development Kit) powered by an updated version of the SDCC toolchain. Provides a C compiler, assembler, linker and a set of libraries.
    *   [API docs: Getting Started](https://gbdk-2020.github.io/gbdk-2020/docs/api/docs_getting_started.html)
    *   [Examples (⭐205)](https://github.com/mrombout/gbdk_playground)
    *   [Documentation, links and tools](https://gbdk-2020.github.io/gbdk-2020/docs/api/docs_links_and_tools.html)

### Game Disassemblies / Syntax highlighting packages

*   [Tetris (⭐33)](https://github.com/vinheim3/tetris-gb-disasm) - Complete Tetris disassembly.

### Related projects / Syntax highlighting packages

*   [GB Studio](https://www.gbstudio.dev/) - Drag and drop game creator with simple, no knowledge required, visual scripting.
    *   [Resources to get started](https://gbstudiocentral.com/resources/)
    *   [Dedicated Discord](https://discord.gg/knRryZWGcm)
    *   [Lets Build a Platformer Game!](https://gumpyfunction.itch.io/lets-build-a-platformer) - A course designed to teach anyone how to create a platformer game using GB Studio 4+.

## [Apr 20, 2021](/content/2021/04/20/README.md)

### Compilers / Misc

*   [Turbo Rascal Syntax Error](https://lemonspawn.com/turbo-rascal-syntax-error-expected-but-begin/) - Complete suite (IDE, compiler, programming language, resource editor) intended for developing games/demos for 8 / 16-bit line of computers, including the Game Boy and Game Boy Color.

## [Apr 14, 2021](/content/2021/04/14/README.md)

### ASM / Music drivers and trackers

*   [Assembly tutorial by David Pello](https://gb-archive.github.io/salvage/tutorial_de_ensamblador/tutorial_de_ensamblador_la_decadence.html) - Good document to learn to produce working asm code for gb. Brief explanations of many important topics. Many examples with commented source code.

### C / Syntax highlighting packages

*   [8-Bit Wonderland (⭐43)](https://github.com/gb-archive/salvage/blob/master/misc/8bit_wonderland.pdf) - Well-written introductory document about how the Game Boy works and how to start developing working code for it.
*   [Infinity (⭐26)](https://github.com/gb-archive/infinity-gbc) - RPG developed by Affinix Software primarily between the years 1999 and 2001. The game never found a publisher and was eventually canceled. Got recently released with the full source, development tools and workflows.

## [Mar 16, 2021](/content/2021/03/16/README.md)

### Retrieving images / Syntax highlighting packages

*   [Arduino Gameboy Printer Emulator (⭐368)](https://github.com/mofosyne/arduino-gameboy-printer-emulator) - Emulate a gameboy printer via the gameboy link cable.
*   [ESP8266 Game Boy Printer (⭐50)](https://github.com/applefreak/esp8266-gameboy-printer) - A device that emulates the Game Boy Printer and lets you retrieve images using WiFi, powered by an ESP8266.
*   [WiFi GBP Emulator (⭐82)](https://github.com/HerrZatacke/wifi-gbp-emulator) - A GameBoy printer emulator which provides the received data over a WiFi connection.
*   [Game Boy WiFi Printer - D1 Mini Shield (⭐25)](https://github.com/cristofercruz/gbp-esp-shield-pcb) - Game Boy Printer interface shield for D1 mini/mini Pro ESP8266 boards.
*   [Game Boy Printer Sniffer (⭐9)](https://github.com/mofosyne/GameboyPrinterSniffer) - Sniff packet communications between a Game Boy and the Printer.

### Changing the camera's behavior / Syntax highlighting packages

*   [Game Boy Camera Canon EF Lens Mount](http://ekeler.com/game-boy-camera-canon-ef-mount)
*   [Game Boy Camera to Canon Lens mount](https://www.thingiverse.com/thing:4337362) - based on the above.
*   [game-boy-camera-frame-replacer (⭐42)](https://github.com/cristofercruz/game-boy-camera-frame-replacer) - Manipulate the ROM of a camera to include custom frames

### Post processing / Syntax highlighting packages

*   [Game Boy Printer Paper Simulation (⭐85)](https://github.com/mofosyne/GameboyPrinterPaperSimulation) - Generate as-if-printed images of digital printed images.
*   [Game Boy Printer Web (⭐76)](https://github.com/HerrZatacke/gb-printer-web) - Gallery app for to the Game Boy camera: import pictures from exports or cartridge dumps and choose color palettes.

## [Mar 15, 2021](/content/2021/03/15/README.md)

### Community

*   [Chat channels](https://gbdev.io/chat)

### Assemblers / Misc

*   [RGBDS (⭐1.7k)](https://github.com/gbdev/rgbds) - Assembler and linker package. [Documentation](https://rgbds.gbdev.io).

### Tools / Graphics utilities

*   [Superfamiconv (⭐202)](https://github.com/Optiroc/SuperFamiconv) - Flexible and composable tile graphics converter supporting Super Nintendo, Game Boy, Game Boy Color, Game Boy Advance, Mega Drive and PC Engine formats.

## [Feb 04, 2021](/content/2021/02/04/README.md)

### Emulator Development / Misc

*   [DMG-01](https://rylev.github.io/DMG-01/public/book/) - An educational Gameboy Emulator in Rust and a companion book explaining its development. *[Oh Boy! Creating a Game Boy Emulator in Rust](https://media.ccc.de/v/rustfest-rome-3-gameboy-emulator)* is a talk given at Rust Fest 18 about this.

### Demos / Syntax highlighting packages

*   [GBVideoPlayer2 (⭐134)](https://github.com/LIJI32/GBVideoPlayer2) - The second iteration of the above demo, which increases the resolution, adds *stereo* PCM audio, and introduces *video compression*.

## [Dec 30, 2020](/content/2020/12/30/README.md)

### Tools / Music drivers and trackers

*   [hUGETracker (⭐383)](https://github.com/SuperDisk/hUGETracker) - A music tracker based on OpenMPT, focused on ease of use, compact output, and embeddability in homebrew games.

## [Dec 23, 2020](/content/2020/12/23/README.md)

### Emulators / Experimental/Proof of Concepts

*   [Emulicious](https://emulicious.net/) - Provides accurate emulation and includes powerful tools such as a profiler and source-level debugging for ASM and C via a [VS Code debug adapter](https://marketplace.visualstudio.com/items?itemName=emulicious.emulicious-debugger).

### Tools / Engines

*   [Retr0 GB](https://bitbucket.org/HellSuffering/retr0-gb/) - An engine for creating games (expands GBDK).

### Tools / Development tools

*   [gbdk-lib-extension (⭐13)](https://github.com/ProGM/gbdk-lib-extension) - A small set of sources and tools for the Game Boy Development Kit by Michael Hope.
*   [mgbdis (⭐335)](https://github.com/mattcurrie/mgbdis) - Game Boy ROM disassembler with RGBDS compatible output.
*   [ROM Header Utility](http://catskull.net/GB-Logo-Generator/) - An online tool to inspect and modify a ROM's header data, including the logo.
*   [romusage (⭐58)](https://github.com/bbbbbr/romusage) - Command line tool for estimating usage (free space) of Game Boy ROMs from a .map, .noi or ihx file. Works with GBDK-2020 and RGBDS.
*   [awake (⭐75)](https://github.com/devdri/awake) - Game Boy decompiler.
*   [Game Boy Text Tools (⭐12)](https://github.com/raphaklaus/gameboy-text-tools) - Set of tools for text manipulation and translation of Game Boy ROMs written in Node.js.

### Tools / Graphics utilities

*   [Harry Mulder's GB Development](http://www.devrs.com/gb/hmgd/intro.html) - Some sources and home of Game Boy Tile Designer (GBTD) and Game Boy Map Builder (GBMB) tools.
*   [Tilemap Studio (⭐546)](https://github.com/Rangi42/tilemap-studio) - A tilemap editor for Game Boy, Color, Advance, and SNES projects. Written in C++ with FLTK.

### Tools / Hardware and ROM utilities

*   [cart-dumper (⭐46)](https://github.com/Palmr/cart-dumper) - Game Boy Cartridge Dumper ROM.
*   [gbcamextract (⭐53)](https://github.com/jkbenaim/gbcamextract) - Extracts photos from Game Boy Camera saves.
*   [Game Boy LCD sniffing (⭐183)](https://github.com/svendahlstrand/game-boy-lcd-sniffing) - Sniff your Game Boy's LCD using a logic analyzer.
*   [swapdump (⭐3)](https://github.com/sanqui/swapdump) - Diagnostic utility for Game Boy flashcarts.
*   [Gameboy-LinkUp (⭐0)](https://github.com/JustinLloyd/Gameboy-LinkUp) - Game Boy LinkUp serial cable networking project.

### C / Syntax highlighting packages

*   [Petris (⭐36)](https://github.com/bbbbbr/Petris) - A puzzle game of shapely pets for the Game Boy Color ([itch.io](https://bbbbbr.itch.io/petris)).

## [Dec 20, 2020](/content/2020/12/20/README.md)

### Testing / Misc

*   [dmg-acid2 (⭐246)](https://github.com/mattcurrie/dmg-acid2) and [cgb-acid2 (⭐90)](https://github.com/mattcurrie/cgb-acid2) - Basic PPU rendering tests.

## [Dec 08, 2020](/content/2020/12/08/README.md)

### ASM / Syntax highlighting packages

*   [sublime-rgbds](https://packagecontrol.io/packages/RGBDS) - A Sublime Text 3 package for RGBDS, including syntax highlighting and some completion snippets.

## [Nov 25, 2020](/content/2020/11/25/README.md)

### Compilers / Experimental/Proof of Concepts

*   [gbdk-go (⭐24)](https://github.com/pokemium/gbdk-go) - A compiler translates Go programs to C code. The output C code is built into GB ROM by GBDK.

## [Oct 31, 2020](/content/2020/10/31/README.md)

### Assemblers / Misc

*   [ASMotor (⭐92)](https://github.com/csoren/asmotor) - Assembler engine and development system targeting Game Boy, among other CPUs. Written by the original RGBDS author. [Documentation (⭐92)](https://github.com/asmotor/asmotor/tree/develop#further-reading).

## [Oct 20, 2020](/content/2020/10/20/README.md)

### Documentation

*   [**Pan Docs**](https://gbdev.github.io/pandocs/) - The single, most comprehensive technical reference to Game Boy available to the public. Corrected, updated and maintained by the community.

### ASM / Music drivers and trackers

*   [GameBoy programming tutorial: Hello World!](https://peterwynroberts.wordpress.com/2014/05/11/gameboy-programming-tutorial-hello-world/) - Step by step tutorial.

## [Sep 12, 2020](/content/2020/09/12/README.md)

### Tools / Music drivers and trackers

*   [Carillon Player](http://gbdev.gg8.se/files/musictools/Aleksi%20Eeben/Carillon%20Editor.zip) - Music Engine.
*   [GBT PLAYER (⭐308)](https://github.com/AntonioND/gbt-player) - A music player library and converter kit.
*   [mmlgb (⭐43)](https://github.com/SimonLarsen/mmlgb) - A MML parser and GBDK sound driver for the Nintendo Game Boy.
*   [XPMCK (⭐27)](https://github.com/bazzinotti/XPMCK) - An MML based music compiler with support for Game Boy & Game Boy Color.

## [Sep 09, 2020](/content/2020/09/09/README.md)

### Testing / Misc

*   [MBC3 RTC test ROM (⭐41)](https://github.com/aaaaaa123456789/rtc3test)

## [Jun 23, 2020](/content/2020/06/23/README.md)

### Documentation

*   [Game Boy Project Report](http://www.cs.columbia.edu/~sedwards/classes/2019/4840-spring/reports/GameBoy.pdf) - Report of an hardware [emulator (⭐8)](https://github.com/kitsuneh/SVGameBoy) (on a Terasic DE1-SoC Board) developed as final project for the CSEE4840 Embedded Systems Design course at Columbia University.

## [Jun 21, 2020](/content/2020/06/21/README.md)

### Cartridges / Opcodes

*   [MBC1 and MBC2 cartridges circuits](http://fms.komkon.org/GameBoy/Tech/Carts.html) - and explanation on how these MBC bank switch and control RAM.

### Emulator Development / Misc

*   [Reverse Engineering fine details of Game Boy hardware](https://www.youtube.com/watch?v=GBYwjch6oEE) - 43 minutes talk by Gekkio given at Disobey 2018 ([errata](https://gekkio.fi/blog/2018-02-05-errata-for-reverse-engineering-fine-details-of-game-boy-hardware.html)).
*   [binjgb debugging hangs](https://binji.github.io/2017/05/03/debugging-hangs.html) - Investigations on emulations quirks.

### ASM / Syntax highlighting packages

*   [rgbds-vscode (⭐81)](https://github.com/DonaldHays/rgbds-vscode) - Visual Studio Code language extension for RGBDS GBZ80 Assembly.
*   [kupman (⭐5)](https://github.com/dubvulture/gbdev) and some other projects.

### C / Syntax highlighting packages

*   [GBDK Programming Video Tutorials](https://www.youtube.com/playlist?list=PLeEj4c2zF7PaFv5MPYhNAkBGrkx4iPGJo) - A series of video tutorials introducing beginners to programming with GBDK.
*   [GB raycaster, Vision-8 (⭐14)](https://github.com/haroldo-ok/really-old-stuff/tree/master/gameboy) - and some other projects.
*   [Dino's Offline Adventure (⭐60)](https://github.com/gingemonster/DinosOfflineAdventure) - A clone of the Google Chrome offline game.
*   [dino-gb (⭐27)](https://github.com/rnegron/dino-gb) - Another clone of the Chrome game.

### Websites / Syntax highlighting packages

*   [pdroms.de](http://pdroms.de/news/gameboy/) - Game Boy releases.

## [May 10, 2020](/content/2020/05/10/README.md)

### Introduction

*   [The Game Boy, a hardware autopsy](https://www.youtube.com/playlist?list=PLu3xpmdUP-GRDp8tknpXC_Y4RUQtMMqEu)
*   [The Ultimate Game Boy Talk](https://media.ccc.de/v/33c3-8029-the_ultimate_game_boy_talk)

### Documentation

*   [Complete Technical Reference](https://gekkio.fi/files/gb-docs/gbctr.pdf) - by Gekkio.

### Peripherals / Opcodes

*   [Edge of Emulation](https://shonumi.github.io/articles.html), a series of articles about emulating and investigating Game Boy accessories. Also available as [technical documents (⭐607)](https://github.com/shonumi/gbe-plus/tree/master/src/docs/technical) in the GBE- emulator documentation.
    *   [Mobile Adapter GB](https://shonumi.github.io/articles/art14.html) - Internet connectivity and DLC on the Game Boy Color.
    *   [The Game Boy Printer](https://shonumi.github.io/articles/art2.html)
    *   [Pocket Sonar](https://shonumi.github.io/articles/art13.html) - A blue cart with built-in sonar hardware.
    *   [Zok Zok Heroes](https://shonumi.github.io/articles/art8.html)  - Zok Zok Heroes' Full Changer, a motion-activated accessory.
    *   [Infrared Madness](https://shonumi.github.io/articles/art11.html) - Infrared communication on the Game Boy Color.
    *   [Game Boy 4-Player Adapter](https://shonumi.github.io/articles/art9.html) - DMG-07.
    *   [Barcode Boy](https://shonumi.github.io/articles/art7.html) - The first Game Boy card-scanner.
    *   [Barcode Taisen Bardigun](https://shonumi.github.io/articles/art6.html) - A late 90s DMG-GBC barcode reader.

### Cartridges / Opcodes

*   Gekkio's cartridge analysis:
    *   [DMG-BEAN-02](http://gekkio.fi/blog/2015-05-18-mooneye-gb-cartridge-analysis-dmg-bean-02.html);
    *   [MBC1](http://gekkio.fi/blog/2015-05-17-mooneye-gb-cartridge-analysis-fortress-of-fear.html);
    *   [no MBC](http://gekkio.fi/blog/2015-02-28-mooneye-gb-cartridge-analysis-tetris.html).
*   Pinout, registers descriptions and VHDL code of some cartridge types on Tauwasser's wiki:
    *   [MBC1](https://wiki.tauwasser.eu/view/MBC1)
    *   [MBC2](https://wiki.tauwasser.eu/view/MBC2)
    *   [MMM01](https://wiki.tauwasser.eu/view/MMM01)

### Emulator Development / Misc

*   [binjgb rewind](https://binji.github.io/2017/12/31/binjgb-rewind.html) - Implementing a *rewind* feature.
*   [About swotGB](https://mitxela.com/projects/swotgb/about) - Notes about the development of a Game Boy emulator in JavaScript.

### Assemblers / Misc

*   [wla-dx (⭐617)](https://github.com/vhelin/wla-dx) - Yet Another GB-Z80/Z80/... Multi Platform Cross Assembler Package. [Documentation](http://www.villehelin.com/wla.txt).

### Emulators / Experimental/Proof of Concepts

*   [Binjgb (⭐617)](https://github.com/binji/binjgb) - 5Kloc emulator that passes most of the tests. *Rewind* feature. Runs in the browser using WebAssembly.
*   [gbe-plus (⭐607)](https://github.com/shonumi/gbe-plus) - A recently rewritten emulator that has a large effort in preserving the functions of obscure accessories (such as IR link, Mobile Network GB, Barcode Boy, GB Printer, local and online GB Serial Link Cable, ... )

### C / Syntax highlighting packages

*   [Bubble Factory (⭐28)](https://github.com/DonaldHays/bubblefactory) - *Vanilla* SDCC (no gbdk).

## [Mar 18, 2020](/content/2020/03/18/README.md)

### Emulators / Experimental/Proof of Concepts

*   [BGB](https://bgb.bircd.org/) - Powerful emulator and debugger. Provides an accurate hardware emulation.

## [Mar 17, 2020](/content/2020/03/17/README.md)

### Community

*   [Forum](https://gbdev.gg8.se/forums/)

### Cartridges / Misc

*   [Introduction to Game Boy Hacking](http://pepijndevos.nl/sha2017/workshop.pdf) - Workshop introducing basic assembly, debugging and reverse engineering.
*   [GBSOUND.txt (⭐57)](https://github.com/bwhitman/pushpin/blob/master/src/gbsound.txt) - A document detailing the Game Boy sound engine.
*   [gbdev FAQs](http://www.devrs.com/gb/files/faqs.html) - Must read by Jeff Frohwein.
*   [Game Boy Bootrom](http://www.neviksti.com/DMG/DMG_ROM.asm) - Commented dump of the DMG bootrom.
*   [Differences between the Z80 and the gameboy's processor](http://www.z80.info/z80gboy.txt)
*   [Gameboy 2BPP Graphics Format](http://www.huderlem.com/demos/gameboy2bpp.html) - Information on how the Game Boy interprets VRAM tile data to color pixels.

### Websites / Syntax highlighting packages

*   [devrs.com/gb](http://devrs.com/gb) - Old home of the scene: examples, sources, complete documentation, guides, tutorials and various tools.

## [Feb 15, 2020](/content/2020/02/15/README.md)

### ASM / Music drivers and trackers

*   [Game Boy Assembly Programming for the Modern Game Developer (⭐168)](https://github.com/ahrnbom/gbapfomgd) - An e-book about making Game Boy games in Assembly.

### ASM / Boilerplates and libraries

*   [GingerBread (⭐139)](https://github.com/ahrnbom/gingerbread) - A software library for making your own Game Boy games. It is made to be used alongside the book [Game Boy Assembly Programming for the Modern Game Developer (⭐168)](https://github.com/ahrnbom/gbapfomgd) which also doubles as documentation.

## [Feb 08, 2020](/content/2020/02/08/README.md)

### Emulators / Experimental/Proof of Concepts

*   [MetroBoy (⭐1.2k)](https://github.com/aappleby/MetroBoy) - A playable, circuit-level simulation of an entire Game Boy.

## [Feb 03, 2020](/content/2020/02/03/README.md)

### Related projects / Syntax highlighting packages

*   [Programming Game Boy Chinese cartridges with an STM32F4](https://dhole.github.io/post/gameboy_cartridge_rw_1/)

## [Jan 03, 2020](/content/2020/01/03/README.md)

### Cartridges / Custom cartridges

*   [Gameboy-MBC5-MBC1-Hybrid (⭐54)](https://github.com/insidegadgets/Gameboy-MBC5-MBC1-Hybrid) - CPLD implementation of a MBC5/MBC1 Hybrid cartridge.

### Related projects / Syntax highlighting packages

*   [GBCartRead (⭐69)](https://github.com/insidegadgets/GBCartRead) - Read ROM, Read RAM or Write RAM from/to a GameBoy Cartridge.
*   [GBxCart-RW (⭐110)](https://github.com/insidegadgets/GBxCart-RW) - A device for reading game ROMs, save games and restoring saves for GB, GBC and GBA carts from your PC via USB.

## [Oct 13, 2019](/content/2019/10/13/README.md)

### Emulator Development / Misc

*   [0dmg](https://jeremybanks.github.io/0dmg/2018/05/23/getting-started.html) - Learning Rust by building a partial Game Boy emulator.

### Related projects / Syntax highlighting packages

*   [Work Master OS](https://translate.google.com/translate?hl=\&sl=ru\&tl=en\&u=https%3A%2F%2Fweb.archive.org%2Fweb%2F20081226145726%2Fhttp%3A%2F%2Fworkmaster.ru%2Findex.php%3Fp%3D8\&sandbox=1) - Russian multi tasking operating system.
*   [GBCamcorder (⭐98)](https://github.com/furrtek/GBCamcorder) - Lo-Fi portable video recorder using a GameBoy Camera cartridge.

## [Sep 14, 2019](/content/2019/09/14/README.md)

### Tools / Graphics utilities

*   [Tilemap GB (⭐72)](https://github.com/bbbbbr/gimp-tilemap-gb) - GIMP image editor plug-in for importing & exporting GBMB and GBTD tilemaps and tilesets (as bitmap images or .GBM/.GBR files).
*   [Tilemap Helper (⭐30)](https://github.com/bbbbbr/gimp-tilemap-helper) - GIMP image editor plug-in for optimizing tile maps and tile sets.

## [May 30, 2019](/content/2019/05/30/README.md)

### Documentation / Opcodes

*   [gb-opcodes](https://gbdev.github.io/gb-opcodes/optables/) - Opcodes table

## [Apr 26, 2019](/content/2019/04/26/README.md)

### C / Syntax highlighting packages

*   [Evoland.gb (⭐46)](https://github.com/flozz/evoland.gb) - A port of the first level of Evoland.

## [Apr 21, 2019](/content/2019/04/21/README.md)

### Cartridges / Custom cartridges

*   [Nekocart (⭐141)](https://github.com/zephray/NekoCart-GB) - Open-source flash cartridge using an Xilinx CPLD as MBC5 ([Post](https://hackaday.io/project/41160-nekocart-cpld-gameboy-cartridge)).
*   [Reiner Ziegler's Game Boy page](http://reinerziegler.de.mirrors.gg8.se/) - Commercial and homemade programmable cartridges and programming systems. Tutorials, wiring and schematics provided.

## [Apr 18, 2019](/content/2019/04/18/README.md)

### Testing / Misc

*   [Mealybug Tearoom Tests (⭐72)](https://github.com/mattcurrie/mealybug-tearoom-tests)

## [Apr 17, 2019](/content/2019/04/17/README.md)

### Compilers / Experimental/Proof of Concepts

*   [gbasm-rs](https://gitlab.com/BonsaiDen/gbasm-rs) - An opinionated Rust based compiler for Game Boy z80 assembly code.

### ASM / Syntax highlighting packages

*   [vectroid.gb](https://gitlab.com/BonsaiDen/vectroid.gb) - Developed with gbasm.

## [Mar 24, 2019](/content/2019/03/24/README.md)

### Related projects / Syntax highlighting packages

*   [Game Boy Link Cable Breakout Board (⭐110)](https://github.com/Palmr/gb-link-cable)
*   [GBCartFlasher firmware (⭐27)](https://github.com/Tauwasser/GBCartFlasher)
*   [VerilogBoy (⭐553)](https://github.com/zephray/VerilogBoy/) - Game Boy compatible console Verilog RTL implementation.

## [Mar 05, 2019](/content/2019/03/05/README.md)

### Game Boy Color / Opcodes

*   [Bootstrap ROM](https://tcrf.net/Game_Boy_Color_Bootstrap_ROM)

### Peripherals / Opcodes

*   [Game Boy Camera RE (⭐94)](https://github.com/AntonioND/gbcam-rev-engineer) - Documentation about GB Camera and tools used to reverse engineer it by using Arduino.

### Cartridges / Custom cartridges

*   [Homebrew-Gameboy-Cartridge (⭐139)](https://github.com/dwaq/Homebrew-Gameboy-Cartridge) - Eagle library, schematic, and board files for a cartridge PCB using an Atmel AT49F040 as ROM.

### Emulator Development / Misc

*   [Decoding Gameboy Z80 opcodes](https://gb-archive.github.io/salvage/decoding_gbz80_opcodes/Decoding%20Gamboy%20Z80%20Opcodes.html) - How to algorithmically decode Game Boy instructions (as opposed to writing one huge switch-case statement).

## [Jan 14, 2019](/content/2019/01/14/README.md)

### ASM / Syntax highlighting packages

*   [waveform-gb (⭐20)](https://github.com/dannye/waveform-gb) - Program visualizing the wave form used by the wave channel. The wave form can be edited freely and playback of the wave is updated immediately.

## [Dec 25, 2018](/content/2018/12/25/README.md)

### ASM / Syntax highlighting packages

*   [rgbds-mode (⭐5)](https://github.com/japanoise/rgbds-mode) - Emacs major mode for RGBDS assembly.

## [Dec 22, 2018](/content/2018/12/22/README.md)

### Demos / Syntax highlighting packages

*   [GBVideoPlayer (⭐105)](https://github.com/LIJI32/GBVideoPlayer) - A technical demo demonstrating how the Game Boy LCD controller can be hacked to make a Game Boy Color play a full motion video in color, together with music.

## [Dec 19, 2018](/content/2018/12/19/README.md)

### Cartridges / Opcodes

*   [GB Rom List](https://github.com/gbdev/awesome-gbdev/blob/master/README.md/CartridgeList.csv) - Navigable table of every game released with details on their cartridges.

### Cartridges / Custom cartridges

*   [Homebrew Gameboy Color Cartridge (⭐76)](https://github.com/Xyl2k/Gameboy-Color-Cartridge) - Board layout for an EEPROM powered cartridge.

### Tools / Graphics utilities

*   [libstdgb (⭐12)](https://github.com/delwink/libstdgb) - A C library of useful Game Boy operations (SDCC).

### ASM / Music drivers and trackers

*   [DMGreport (⭐64)](https://github.com/lancekindle/DMGreport) - Game programming tutorials in assembly.

### ASM / Sources

*   [EmmaEwert's experiments (⭐25)](https://github.com/EmmaEwert/gameboy) - A collection of prototype programs, mostly just toying around. Among others, a daylight effect, transparency and a weather effect.

### ASM / Syntax highlighting packages

*   [Vim syntax file for the Game Boy assembler RGBASM](http://www.vim.org/scripts/script.php?script_id=819) - Vim syntax highlighting for RGBDS assembly.
*   [Vim syntax file for RGBDS (⭐11)](https://github.com/Leandros/dotfiles/blob/master/.vim/syntax/rgbds.vim) - Another Vim syntax highlighting file for RGBDS assembly.
*   [Z80 Assembly support for Visual Studio Code (⭐38)](https://github.com/Imanolea/z80asm-vscode)
*   [minesweepGB (⭐14)](https://github.com/lancekindle/minesweepGB)
*   [Libbet and the Magic Floor (⭐41)](https://github.com/pinobatch/libbet)

### Reverse Engineering / Syntax highlighting packages

*   [Reverse engineering Kirby's Dreamland 2](http://ecc-comp.blogspot.it/2016/03/reverse-engineering-kirbys-dreamland-2.html)
*   [pokemontools (⭐355)](https://github.com/pret/pokemon-reverse-engineering-tools) - a python module that provides various reverse engineering components for various Pokémon games.
*   [Reverse Engineering a Gameboy ROM with radare2](https://www.megabeets.net/reverse-engineering-a-gameboy-rom-with-radare2) - A walkthrough to reverse engineer a Game Boy ROM challenge using radare2.
*   [Disassembling Link's Awakening](http://kemenaran.winosx.com/posts/category-disassembling-links-awakening/) - A series of blog posts about disassembling Link's Awakening DX.
*   [Reverse Engineering the GameBoy Tetris (⭐27)](https://github.com/h3nnn4n/Reverse-Engineering-the-GameBoy-Tetris)

### Related projects / Syntax highlighting packages

*   [gbos (⭐29)](https://github.com/ekimekim/gbos) - A basic operating system for the Game Boy.

## [Dec 13, 2018](/content/2018/12/13/README.md)

### Tools / Graphics utilities

*   [Game Boy Tile Data Generator (⭐91)](https://github.com/chrisantonellis/gbtdg) - HTML5 / JS web application that will convert bitmap images to hexadecimal data appropriate for use in tile based graphical applications, specifically GB.

## [Nov 19, 2018](/content/2018/11/19/README.md)

### Tools / Graphics utilities

*   [tpp1 (⭐25)](https://github.com/TwitchPlaysPokemon/tpp1) - Definition and specification of a custom GB/GBC memory/hardware mapper, as a functional superset of MBC.

## [Oct 22, 2018](/content/2018/10/22/README.md)

### Game Boy Color / Opcodes

*   [Unused Palettes](https://tcrf.net/Notes:Game_Boy_Color_Bootstrap_ROM)

### Peripherals / Opcodes

*   [Dan Docs](https://shonumi.github.io/dandocs.html) - Obscure Game Boy hardware documentation.
*   [DMG-07 Technical Documentation](https://raw.githubusercontent.com/shonumi/gbe-plus/master/src/docs/technical/DMG_07.txt)

## [Oct 06, 2018](/content/2018/10/06/README.md)

### Tools / Graphics utilities

*   [vtGBte (⭐36)](https://github.com/paul-arutyunov/vtGBte) - A minimalistic ncurses tile editor.

## [Oct 02, 2018](/content/2018/10/02/README.md)

### Emulator Development / Misc

*   [binjgb on the web](https://binji.github.io/2017/02/26/binjgb-on-the-web-part-1.html) - Porting of the binjgb emulator to Web Assembly. [(Part 2)](https://binji.github.io/2017/02/27/binjgb-on-the-web-part-2.html)

## [Oct 01, 2018](/content/2018/10/01/README.md)

### Emulators / Experimental/Proof of Concepts

*   [mGBA (⭐7.8k)](https://github.com/mgba-emu/mgba) - Modern cross platform GBA emulator which also runs GB/GBC games.

## [Sep 30, 2018](/content/2018/09/30/README.md)

### Demos / Syntax highlighting packages

*   [matrix-rain-gb (⭐32)](https://github.com/wtjones/matrix-rain-gb) - A Matrix digital rain effect in assembler.

## [Sep 28, 2018](/content/2018/09/28/README.md)

### Hardware / Opcodes

*   [The Game Boy Project](http://marc.rawer.de/Gameboy/Docs/GBProject.pdf) - Provides a study on the hardware and detailed constructional information for the implementation of three 8-bit bidirectional parallel ports.

### Peripherals / Opcodes

*   [Creating photo realistic images with neural networks and a Gameboy Camera](http://www.pinchofintelligence.com/photorealistic-neural-network-gameboy/)

### Emulator Development / Misc

*   [Writing a Game Boy emulator, Cinoop](https://cturt.github.io/cinoop.html)
*   [RealBoy Emulator](https://realboyemulator.wordpress.com/posts/) - A series of posts about the design and implementation of the RealBoy Emulator.
*   [Codeslinger](http://www.codeslinger.co.uk/pages/projects/gameboy.html) - Another series of posts documenting the building of an emulator.
*   [Why did I spend 1.5 months creating a Gameboy emulator?](http://blog.rekawek.eu/2017/02/09/coffee-gb/) - Blog post.
*   [Porting a GO Game Boy emulator to WebAssembly](https://djhworld.github.io/post/2018/09/21/i-ported-my-gameboy-color-emulator-to-webassembly/)

### Testing / Misc

*   [Blargg's test roms](http://gbdev.gg8.se/files/roms/blargg-gb-tests/)
*   [Gekkio's test roms](https://gekkio.fi/files/mooneye-gb/latest/)
*   [SameSuite (⭐49)](https://github.com/LIJI32/SameSuite)
*   [GB Accuracy Tests](http://tasvideos.org/EmulatorResources/GBAccuracyTests.html)
*   [144p Test Suite (⭐299)](https://github.com/pinobatch/240p-test-mini/tree/master/gameboy) - Port of Artemio Urbina's 240p Test Suite to the Game Boy.

### Emulators / Experimental/Proof of Concepts

*   [Mooneye GB (⭐969)](https://github.com/Gekkio/mooneye-gb) - Research project and emulator in Rust.

### C / Syntax highlighting packages

*   [flappybird-gameboy (⭐15)](https://github.com/pashutk/flappybird-gameboy)
*   [fbgb (⭐3)](https://github.com/gb-archive/fbgb)

## [Sep 24, 2018](/content/2018/09/24/README.md)

### Hardware / Opcodes

*   [Related custom hardware (⭐382)](https://github.com/Gekkio/gb-hardware) - by Gekkio.
*   [ESP8266 GB Dev Board (⭐29)](https://github.com/applefreak/esp8266-gameboy-dev-board) - Dev board for Game Boy accessories development, powered by ESP8266.

### Peripherals / Opcodes

*   [Ben Heck Reverse Engineers Game Boy Printer](https://www.youtube.com/watch?v=43FfJvd-YP4) (Errata: the used thermal paper is expired, 4 colors are actually printable).

### Cartridges / Opcodes

*   [MBC1+RAM+Battery cartridge Schematic](http://www.devrs.com/gb/files/mbc1.gif) - First schematics by Jeff Frohwein.

### Emulators / Experimental/Proof of Concepts

*   [SameBoy (⭐2.3k)](https://github.com/LIJI32/SameBoy) - Accurate emulator with a wide range of powerful debugging features.

### Related projects / Syntax highlighting packages

*   [liblsdj (⭐114)](https://github.com/stijnfrishert/liblsdj) - Utility library for interacting with the LSDj save format (.sav), song files (.lsdsng) and more.
*   [lsdpatch (⭐220)](https://github.com/jkotlinski/lsdpatch) - Tool for modifying samples, fonts and palettes on LSDj ROM images.

### Directories / Syntax highlighting packages

*   [The Game Boy Archive - Salvage (⭐43)](https://github.com/gb-archive/salvage) - Historical archive of software, old articles, FAQs and various documents.

## [Aug 11, 2018](/content/2018/08/11/README.md)

### Compilers / Experimental/Proof of Concepts

*   [Wiz (⭐442)](https://github.com/wiz-lang/wiz) - A high-level assembly language for writing homebrew on retro console platforms (Game Boy, NES, Atari 2600, and more).
*   [gbforth (⭐152)](https://github.com/ams-hackers/gbforth) - A Forth-based Game Boy development kit.
*   [gbasm (⭐132)](https://github.com/BonsaiDen/gbasm) - A JavaScript based compiler for Game Boy z80 assembly code.
*   [tniASM](http://www.tni.nl/products/tniasm.html) - Macro Assembler.
*   [Assembler (⭐120)](https://github.com/ulrikdamm/Assembler) - written in Swift.

### Tools / Engines

*   [ZGB (⭐797)](https://github.com/Zal0/ZGB) - A little engine for creating games for the original Game Boy (expands gbdk, more info [here](http://zalods.blogspot.com/2017/01/zgb-little-engine-for-game-boy.html)).

### Tools / Graphics utilities

*   [GBTiles (⭐16)](https://github.com/bashaus/gbtiles) - Converts .GBR files created with Harry Mulder's Tile Designer (GBTD) and .GBM files created with Harry Mulder's Map Builder (GBMB) to different formats for use with the Game Boy and GBDK.
*   [bmp2cgb (⭐28)](https://github.com/gitendo/bmp2cgb) - Graphics converter for Game Boy Color development providing real time palette adjustments.
*   [png2gb (⭐21)](https://github.com/LuckyLights/png2gb) - CLI tool to convert image file to game boy .c array.
*   [brewtool](http://make.vg/brewtool/) - A collection of primitive editor/converter tools for making assets used with homebrew ROM development.

## [Jul 17, 2018](/content/2018/07/17/README.md)

### Documentation

*   [The Cycle-Accurate Game Boy Docs (⭐209)](https://github.com/AntonioND/giibiiadvance/blob/master/docs/TCAGBD.pdf) - A precise documentation by AntonioND to make a cycle-accurate Game Boy emulator.

### Related projects / Syntax highlighting packages

*   [gameboy-brainfuck (⭐17)](https://github.com/bitnenfer/gameboy-brainfuck) - Brainf\*ck interpreter.
*   [gbfk (⭐2)](https://github.com/elseyf/gbfk) - Brainf\*ck interpreter, with input.

## [Jun 20, 2018](/content/2018/06/20/README.md)

### ASM / Music drivers and trackers

*   [hardware.inc (⭐165)](https://github.com/tobiasvl/hardware.inc) - Standard include file containing Game Boy hardware definitions for use in RGBDS projects.

## [Jun 09, 2018](/content/2018/06/09/README.md)

### ASM / Syntax highlighting packages

*   [Tuff (⭐313)](https://github.com/BonsaiDen/Tuff.gb)
*   [2048-gb (⭐117)](https://github.com/Sanqui/2048-gb)
*   [Snake](https://bitbucket.org/Sanqui/snake/src/?at=master)
*   [Lazerpong (⭐14)](https://github.com/huderlem/lazerpong)
*   [Geometrix (⭐32)](https://github.com/AntonioND/geometrix)
*   [µCity (⭐493)](https://github.com/AntonioND/ucity)
*   [Carazu (⭐20)](https://github.com/mholtkamp/carazu)
*   [Snake-gb (⭐23)](https://github.com/DonaldHays/snake-gb)
*   [GB303 (⭐141)](https://github.com/furrtek/GB303) - GB303 wavetable-based TB-303 style synthesizer for the Nintendo Game Boy.
*   [Sushi (⭐5)](https://github.com/JustSid/Sushi)
*   [Flappy-boy-asm (⭐94)](https://github.com/bitnenfer/flappy-boy-asm)
*   [Adjustris (⭐15)](https://github.com/tbsp/Adjustris)
*   [GBSlides (⭐31)](https://github.com/Kartones/gameboy) - A simple Game Boy Powerpoint-like slides viewer.
*   [Pokered-gbc (⭐184)](https://github.com/dannye/pokered-gbc) - Pokémon Red remade with full GBC support.
*   [ToyToy (⭐10)](https://github.com/tslanina/Retro-GameBoyColor-ToyToy)
*   [StefaN (⭐4)](https://github.com/tslanina/Retro-GameBoyColor-StefaN) - Fourway Breakout clone.
*   [Galaxia (⭐4)](https://github.com/tslanina/Retro-GameBoyColor-Galaxia)
*   [desgb (⭐14)](https://github.com/sanqui/desgb) - DES encryption.
*   [superhappyfunbubbletime (⭐6)](https://github.com/l0k1/superhappyfunbubbletime)

### C / Syntax highlighting packages

*   [FlappyBoy (⭐22)](https://github.com/bitnenfer/FlappyBoy)
*   [Squishy the Turtle (⭐8)](https://github.com/cppchriscpp/SquishyTheTurtle)
*   [Quadratino (⭐12)](https://github.com/avivace/quadratino)
*   [Doctor How (⭐28)](https://github.com/elfgames/doctorhow)
*   [GBsnake (⭐32)](https://github.com/brovador/GBsnake)
*   [gb-mines (⭐37)](https://github.com/andreasjhkarlsson/gb-mines)
*   [oranges](http://www.atari2600land.com/gameboy/oranges.html)
*   [red hot princess carnage (⭐6)](https://github.com/Imanolea/bitbitjam3_red_hot_princess_carnage)
*   [Hives](https://refreshgames.co.uk/2017/04/24/ludum-dare-38-entry-hives/)
*   [GBC Atari Boxing (⭐4)](https://github.com/rubfi/gbc-atari-boxing) - Atari 2600 Boxing clone for the Game Boy (Color).
*   [PostBot (⭐8)](https://github.com/MasterIV/PostBot)
*   [Guns & Riders (⭐14)](https://github.com/kanfor/gunsridersgameboy)

### Demos / Syntax highlighting packages

*   [Back to Color (⭐26)](https://github.com/AntonioND/back-to-color)
*   [beach-gbc (⭐14)](https://github.com/vegard/beach-gbc)
*   [CUTE DEMO (⭐40)](https://github.com/mills32/CUTE_DEMO)
*   [`10 PRINT` Game Boy](https://github.com/svendahlstrand/10-print-game-boy)
*   [Roboto Demo (⭐28)](https://github.com/naavis/roboto-demo)

## [Jun 08, 2018](/content/2018/06/08/README.md)

### Game Disassemblies / Syntax highlighting packages

*   [Pokémon Yellow (⭐913)](https://github.com/pret/pokeyellow)
*   [Pokémon Gold and Silver (⭐749)](https://github.com/pret/pokegold)
*   [pokegold-spaceworld (⭐408)](https://github.com/pret/pokegold-spaceworld) - Pokémon Gold and Silver 1997 Space World demo.
*   [Link's Awakening DX (⭐924)](https://github.com/mojobojo/LADX-Disassembly)
*   [Oracle of Ages (⭐227)](https://github.com/drenn1/ages-disasm)
*   [FX Hammer (⭐9)](https://github.com/DevEd2/FXHammer-Disasm)
*   [Harvest Moon 3 (⭐19)](https://github.com/sanqui/hm3)

## [Jun 01, 2018](/content/2018/06/01/README.md)

### ASM / Boilerplates and libraries

*   [rgbds-template (⭐43)](https://github.com/nezticle/rgbds-template) - Basic hello-world example for Game Boy using RGBDS.
*   [Game Boy Assembly Language Primer](http://www.devrs.com/gb/files/galp.zip) - Simple template code with memory defines, copy routines and IBM font tilemap.
*   [bootstrap.gb (⭐33)](https://github.com/yenatch/bootstrap.gb) - An example Game Boy project.
*   [Gameboy Boilerplate (⭐31)](https://github.com/junebug12851/GameboyBoilerplateProj) - Boilerplate project to move quicker into the actual assembly code for your game.

## [May 21, 2018](/content/2018/05/21/README.md)

### Related projects / Syntax highlighting packages

*   [Game Boy video effects (⭐5)](https://github.com/ChaosCabbage/crazy-gameboy-video-experiments) - Some little experiments using the STAT interrupt to do funny video manipulations.

## [Mar 13, 2018](/content/2018/03/13/README.md)

### Related projects / Syntax highlighting packages

*   [Sniffing Game Boy serial traffic with an STM32F4](https://dhole.github.io/post/gameboy_serial_1/)
*   [Virtual Game Boy Printer with an STM32F4](https://dhole.github.io/post/gameboy_serial_2/)
*   [Printing on the Game Boy Printer using an STM32F4](https://dhole.github.io/post/gameboy_serial_3/)
*   [Pokemon Pocket Computer:](https://tilde.town/~minerobber/techwriteups/pokemonpc.html) - What is it and how to use it to make cheat codes.
*   [Booting the Game Boy with a custom logo](https://dhole.github.io/post/gameboy_custom_logo/) - Bypassing the Nintendo logo check.
*   [Nintendo's fake logos](http://fuji.drillspirits.net/?post=87) - Every cartridge has to show the authentic logo to be considered valid and be run, but obviously some companies managed to exploit the check system.

### Websites / Syntax highlighting packages

*   [Handheld Underground](http://hhug.me) - Unlicensed games, blog posts about Game Boy, home of the hhugboy emulator.

## [Mar 05, 2018](/content/2018/03/05/README.md)

### Related projects / Syntax highlighting packages

*   [Digitized Speech in Game Boy Games](https://youtube.com/watch?v=1lzHfLYzyRM)

## [Jan 11, 2018](/content/2018/01/11/README.md)

### ASM / Music drivers and trackers

*   [assemblydigest (⭐75)](https://github.com/assemblydigest/gameboy) - Exploring Game Boy programming techniques:
    *   [Making an Empty Game Boy ROM (in Wiz)](https://assemblydigest.tumblr.com/post/77203696711/tutorial-making-an-empty-game-boy-rom-in-wiz)
    *   [Making Art for the Game Boy](https://assemblydigest.tumblr.com/post/77404621743/tutorial-making-art-for-the-game-boy)

## [Jan 09, 2018](/content/2018/01/09/README.md)

### Directories / Syntax highlighting packages

*   [Archive of related files](http://gbdev.gg8.se/files/)
*   [The Game Boy Archive](https://github.com/gb-archive) - A library of Game Boy related software, hardware and literature. Aimed to mirror and preserve old and fragmented contributions from the last three decades.

## [Jan 04, 2018](/content/2018/01/04/README.md)

### Hardware / Opcodes

*   [DMG Schematics](http://gbdev.gg8.se/wiki/articles/DMG_Schematics) - Hardware schematics.
*   [Game Boy hardware database](https://gbhwdb.gekkio.fi/) - Data and photos of various types of Game Boy consoles.

## [Dec 04, 2017](/content/2017/12/04/README.md)

### Cartridges / Custom cartridges

*   [Wolf](http://www.happydaze.se/wolf/) - Game Boy cartridge with co-processor.

### Related projects / Syntax highlighting packages

*   [mGB (⭐279)](https://github.com/trash80/mGB) - A Game Boy cartridge program that enables the Game Boy to act as a full MIDI supported sound module.
*   [GBVisualizer (⭐29)](https://github.com/LIJI32/GBVisualizer) - Demonstrating the use of two undocumented Game Boy Color registers, nicknamed PCM12 (FF76) and PCM34 (FF77), which can be used to read the current PCM amplitude of the 4 APU channels.
*   [gbcpu (⭐9)](https://github.com/jdeblese/gbcpu) - A CPU and peripherals implementing the Game Boy instruction set and functionality.

## [Nov 20, 2017](/content/2017/11/20/README.md)

### ASM / Timings

*   [Video Timing (⭐9)](https://github.com/jdeblese/gbcpu/wiki/Video-Timing)

## [Nov 16, 2017](/content/2017/11/16/README.md)

### ASM / Music drivers and trackers

*   [Super Game Boy development](https://imanoleasgames.blogspot.no/2016/12/games-aside-1-super-game-boy.html) - Step by step tutorial to implement Super Game Boy features (frame and palettes).

## [Nov 08, 2017](/content/2017/11/08/README.md)

### Cartridges / Opcodes

*   [AntonioND's docs (⭐209)](https://github.com/AntonioND/giibiiadvance/tree/master/docs) - Corrected schematics and infos on cartridge header data.

### Related projects / Syntax highlighting packages

*   [papiGB (⭐17)](https://github.com/diegovalverde/papiGB) - Game Boy Classic fully functional FPGA implementation from scratch.

## [Nov 03, 2017](/content/2017/11/03/README.md)

### Related projects / Syntax highlighting packages

*   [ArduinoBoy (⭐378)](https://github.com/trash80/Arduinoboy) - Serial communication (MIDI) from an Arduino to the Game Boy for music applications such as LittleSoundDJ, Nanoloop, and mGB.

## [Oct 31, 2017](/content/2017/10/31/README.md)

### Related projects / Syntax highlighting packages

*   [gb-save-states (⭐196)](https://github.com/mattcurrie/gb-save-states) - Patches to add save state support to Game Boy games when playing on the original hardware.

## [Sep 14, 2017](/content/2017/09/14/README.md)

### Cartridges / Custom cartridges

*   [Emulating a GameBoy Cartridge](https://dhole.github.io/post/gameboy_cartridge_emu_1/) - Emulating the functionality of a Game Boy cartridge with the development board STM32F4.

## [Aug 09, 2017](/content/2017/08/09/README.md)

### Peripherals / Opcodes

*   [Mobile Game Boy Adapter](https://bulbapedia.bulbagarden.net/wiki/Mobile_Game_Boy_Adapter)
*   [GB KISS LINK MODEM](http://nectaris.tg-16.com/GB-KISS-LINK-FAQ-hudson-gameboy-nectaris.html)

## [Jun 18, 2017](/content/2017/06/18/README.md)

### Game Disassemblies / Syntax highlighting packages

*   [Pokémon Pinball (⭐207)](https://github.com/pret/pokepinball)
*   [Pokémon TCG (⭐338)](https://github.com/pret/poketcg)

## [Apr 21, 2017](/content/2017/04/21/README.md)

### C / Syntax highlighting packages

*   [GBDK Configuring and Programming Tutorial](https://videlais.com/2016/07/03/programming-game-boy-games-using-gbdk-part-1-configuring-programming-and-compiling/) - Configuring GBDK, Using Tiles, Colliding Sprites, GBTD, GBMB, Memory Management and ROM Banking.

## [Apr 16, 2017](/content/2017/04/16/README.md)

### Cartridges / Opcodes

*   [Cartridges PCB photos](https://imgur.com/a/D5bpC)

## [Feb 26, 2017](/content/2017/02/26/README.md)

### ASM / Timings

*   [Nitty Gritty Gameboy Cycle Timing](http://blog.kevtris.org/blogfiles/Nitty%20Gritty%20Gameboy%20VRAM%20Timing.txt)
*   [GameBoy Color DMA-Transfers v0.0.1](http://gameboy.mongenel.com/dmg/gbc_dma_transfers.txt)
*   [STAT interrupt timings](http://gameboy.mongenel.com/dmg/istat98.txt)

### Blog posts / Syntax highlighting packages

*   [FlappyBoy: Making a simple Game Boy Game](http://voidptr.io/blog/2017/01/21/GameBoy.html)

### Related projects / Syntax highlighting packages

*   [ArduinoGameBoy (⭐172)](https://github.com/drhelius/arduinogameboy) - Arduino based Game Boy cartridge reader and writer.

## [Feb 06, 2017](/content/2017/02/06/README.md)

### Related projects / Syntax highlighting packages

*   [Ostrich (⭐43)](https://github.com/PumpMagic/ostrich) - A Game Boy Sound System player written in Swift.

## [Jan 31, 2017](/content/2017/01/31/README.md)

### ASM / Music drivers and trackers

*   [Beginner's Guide to Reverse Engineering GB](http://web.archive.org/web/20150511145100/http://www.bennvenn.com/Beginners_Guide_To_Reverse_Engineering.htm) - Some starting tips on disassembling and reverse engineering.

## [Jan 08, 2017](/content/2017/01/08/README.md)

### C / Syntax highlighting packages

*   [GBDK Tutorial](https://refreshgames.co.uk/2016/04/18/gameboy-tutorial-rom/) - Fairly minimal game demo for getting started with GBDK.

## [Dec 18, 2016](/content/2016/12/18/README.md)

### Cartridges / Opcodes

*   [Gekkio's Game Boy cartridge types](http://gekkio.fi/blog/2015-02-14-mooneye-gb-gameboy-cartridge-types.html) - An overview on existing cartridge types.
*   [Game Boy Cartridges Schematics](http://www.devrs.com/gb/files/gb.html) - Schematics for MBC2 and MBC3 types.
*   [Game Boy cartridge PCB photos](http://gekkio.fi/blog/2016-03-19-game-boy-cartridge-pcb-photos.html)

### C / Syntax highlighting packages

*   [Grooves Game Boy Programming (⭐92)](https://github.com/gbdk-salvage/grooves-game-boy-programming) - A complete set of lessons about implementing various game mechanics in a Game Boy game.
*   [GBDK Sprite](http://gbdev.gg8.se/wiki/articles/GBDK_Sprite_Tutorial) - Presents a workflow for getting multiple sprites to display and animate.
*   [GBDK Color](http://gbdev.gg8.se/wiki/articles/GBDK_Color_Tutorial) - Extends your knowledge of basic spriting on the Game Boy by adding colors to sprites, backgrounds and the window layer.
*   [GBDK Joypad](http://gbdev.gg8.se/wiki/articles/GBDK_Joypad_Tutorial) - Details the use of the joypad with GBDK.

## [Oct 11, 2016](/content/2016/10/11/README.md)

### Game Disassemblies / Syntax highlighting packages

*   [Pokémon Red/Blue (⭐5.1k)](https://github.com/pret/pokered)
*   [Pokémon Crystal (⭐2.6k)](https://github.com/pret/pokecrystal)

### Related projects / Syntax highlighting packages

*   [Piglet (⭐45)](https://github.com/danShumway/Piglet) - A LUA-driven AI that plays classic Game Boy color games using experimentation. In active development.

## [Sep 07, 2016](/content/2016/09/07/README.md)

### C / Syntax highlighting packages

*   [How to Write a Simple Side Scrolling Game](http://pastebin.com/F3tHLj68) - Old (but still relevant) tutorial.

### Related projects / Syntax highlighting packages

*   [fpgaboy (⭐99)](https://github.com/trun/fpgaboy) - Implementation Nintendo's Game Boy console on an FPGA.