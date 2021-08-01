## So what's a bit of metadata got to do with me?

All the information associated with a song (artist names, song titles, promo links, etc) is referred to as "metadata". In a traditional music library, this information is baked right into each audio file. In SoundBounds, however, you specify it all in your `sb.json` file. There are several reasons for this, but here's the most important one: external metadata is easier to track and maintain in a resource pack! SoundBounds was developed as part of a community project (Crypts and Creepers), and one of its main goals is to ensure proper and full accreditation of the many excellent musicians who have worked on our soundtrack.

Your `sb.json` file is the glue that will hold your resource pack together. SoundBounds (the mod) relies heavily on the metadata and filenames specified in this file, so it's crucial that you get them right. Consider using a JSON validator/linter to ensure the correctness of your specification. I personally use [coc-json for neovim](https://github.com/neoclide/coc-json), but there are many available online as well.

If you're a programmer, you can find the full metadata spec [here](https://github.com/ciarandeg/SoundBounds/blob/master/common/src/main/kotlin/com/ciarandg/soundbounds/common/metadata/JsonMeta.kt). Much more readable than actual JSON! For everyone else, there's an example `sb.json` file at the bottom of this page. Before we get there, though, let me explain the three main components of your `sb.json` file.

## Composers

This is where you list every composer or individual artist who has contributed to songs in your resource pack. Optionally, you can provide a promo URL, which will be clickable in-game!

## Groups

Here you can specify groups containing one or more of the composers specified in the composers section. Group names are also clickable in-game, and will display a list of each member of that group.

## Songs

Here you will specify the metadata for each and every song in your resource pack. For each song, you must provide the following information:
- A song ID, which will be used as an in-game handle for your song
- A title
- Whether the song is by a group or a single composer
- Whether the song loops
- The artist name (a group or a composer, depending on what you said above)
- At least one body filename
- A list of zero or more tags, which can be used to search for songs in-game

Optionally you can include:
- A list of featured composers
- A head filename, which will play at the beginning of your song and never loop (use this for looping songs with non-looping intros)

## An example `sb.json` file
```json
{
  "composers": {
    "Shift+": { "promo": "https://soundcloud.com/landonhilde" },
    "equiston": { "promo": "http://equiston.com" },
    "Arcane Strain": { "promo": "https://arcanestrain.bandcamp.com/" },
    "Little": { "promo": "https://www.francescodagostinomusic.com/" },
    "Cashwarrior": { "promo": "https://www.youtube.com/channel/UCTIYS4YXyp-Rwoo2BRNz_qA" },
    "Withered Rose": { "promo": "https://witheredrose.bandcamp.com/" },
    "Sinnoh": { "promo": "https://soundcloud.com/sinn0h" },
    "Vinh": {}
  },
  "groups": {
    "Hellgoop": [ "Arcane Strain", "Withered Rose", "Vinh" ]
  },
  "songs": {
    "agoora": {
      "title":   "Agoora",
      "byGroup": false,
      "loop":    true,
      "artist":  "equiston",
      "bodies":  [ "agoora" ],
      "tags":    [ "agoora", "slime", "upbeat" ]
    },
    "artisan_agoora": {
      "title":   "Artisan Agoora",
      "byGroup": false,
      "loop":    true,
      "artist":  "Little",
      "featuring": [ "Cashwarrior" ],
      "head":    "artisan_agoora_intro",
      "bodies":  [ "artisan_agoora_loop" ],
      "tags":    [ "slime", "agoora", "magical", "accordion", "happy" ]
    },
    "dark_bubbles": {
      "title":   "Dark Bubbles",
      "byGroup": false,
      "loop":    false,
      "artist":  "Shift+",
      "bodies":  [ "dark_bubbles" ],
      "tags":    [ "slime", "ambient", "synths", "water", "dark", "sewer" ]
    },
    "foul_water": {
      "title":   "Foul Water",
      "byGroup": false,
      "loop":    false,
      "artist":  "Sinnoh",
      "bodies":  [ "foul_water" ],
      "tags":    [ "slime", "sewer", "anxious", "synthy", "dark" ]
    },
    "scorched_wastes": {
      "title":   "The Scorched Wastes",
      "byGroup": true,
      "loop":    false,
      "artist":  "Hellgoop",
      "bodies":  [ "scorched_wastes" ],
      "tags":    [ "slime", "quarry", "tribal", "drums", "intense" ]
    },
    "slime_down": {
      "title":   "A Good Old-Fashioned Slime-Down (Whatever That Means)",
      "byGroup": false,
      "loop":    false,
      "artist":  "Arcane Strain",
      "bodies":  [ "slime_down" ],
      "tags":    [ "dance", "slime", "groove", "fun", "upbeat" ]
    }
  }
}
```