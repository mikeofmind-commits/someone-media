Shared theme music is uploaded in Developer Tools and stored in the database, so every user hears it.

This folder is only a fallback for a track that is not in the database.
Add a file here only if you cannot use Developer Tools, then point at it from manifest.json:

{
  "christmas": "christmas.mp3"
}

Theme names: default, halloween, christmas, newyears, lunarnewyear, stpatricks, easter, july4, valentines, thanksgiving, veterans, aprilfools
Formats: wav, mp3, ogg
A theme with no database track and no manifest line keeps its generated music.
