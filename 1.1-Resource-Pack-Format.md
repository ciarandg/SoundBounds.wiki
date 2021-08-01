SoundBounds uses an unconventional resource pack format. Here is an example of the required file structure:
```
.
├── assets
│   └── soundbounds
│       ├── music
│       │   ├── agoora.ogg
│       │   ├── aquatic_sewers.ogg
│       │   ├── artisan_agoora_intro.ogg
│       │   ├── artisan_agoora_loop.ogg
│       │   ├── badlands_intro.ogg
│       │   ├── badlands_loop.ogg
│       │   ├── black_whistle.ogg
│       │   ├── bright_canals.ogg
│       │   ├── dark_bubbles.ogg
│       │   ├── dissipate.ogg
│       │   ├── drifting.ogg
│       │   ├── drunk_rats.ogg
│       │   ├── echoes.ogg
│       │   ├── foul_water.ogg
│       │   ├── googunk_intro.ogg
│       │   ├── googunk_loop.ogg
│       │   ├── gootopia.ogg
│       │   ├── infested_tomb.ogg
│       │   ├── litter_lord.ogg
│       │   ├── lost_to_time_intro.ogg
│       │   ├── lost_to_time_loop.ogg
│       │   └── memories_bind_us.ogg
│       └── sb.json
├── pack.mcmeta
└── pack.png
```
As you can see, SoundBounds uses Minecraft's `pack.mcmeta` and `pack.png` files, as well as some of its standard directory structure, but uses an `sb.json` file instead of `sounds.json` and keeps all ogg files under a single `music` directory in `assets/soundbounds`. Although the `.ogg` files in this example have a consistent naming scheme, there is no such requirement; all audio filenames will be specified inside your `sb.json` file.

Note that SoundBounds requires all audio assets to be `.ogg` files. I use FFmpeg for all my transcoding needs, but there are lots of alternatives out there. Additionally, keep in mind that your metadata and audio files **must** be stored under `assets/soundbounds`. You can't switch the `soundbounds` directory out for some other name.