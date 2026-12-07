PILLARS OF THE EAST
A Masonic educational game. Created by Martin Bogardus.

HOW TO PUT IT ON YOUR LODGE WEBSITE
1. Unzip this file.
2. Upload the folder "pillar-of-the-east" to your website, keeping
   the file name index.html exactly as it is.
3. Link to it, for example:  https://stonelodge890.com/pillar-of-the-east/
   (Use whatever address your web host shows for the folder.)

GOOD TO KNOW
- index.html is the game. how-to-play.html is the player's guide; keep it
  in the same folder (the game's title screen links to it). You can also
  link to it directly:  https://stonelodge890.com/pillar-of-the-east/how-to-play.html
- It needs an internet connection the first time it loads, because the
  3D lodge uses the three.js library from cdnjs.cloudflare.com.
- Players' progress is saved in their own browser for that address.
  When you update the game, replace index.html in the same place and
  keep the same name, and nobody loses their place.
- The game collects no data about players.

MAKING IT YOUR LODGE'S GAME
The game names no lodge unless you tell it to. Open index.html in any
text editor and find the block near the top marked "YOUR LODGE":

  const LODGE={
    name:'Stone Lodge',
    number:'890',
    motto:'Ask. Seek. Belong.',
    website:'https://stonelodge890.com',
    jurisdiction:'S:West Virginia'
  };

Change these to your own lodge. The title screen then reads
"Presented by <your lodge>", the Lodge No. box is filled in, and new
players start with your jurisdiction. Leave name as '' to show no lodge.
how-to-play.html has a matching, shorter LODGE block at the bottom.

The author's credit in the About page is required by the licence:
please keep it.

LICENCE
Copyright (c) 2026 Martin Bogardus. Code: GNU GPL v3 or later, with the
additional term that the author's name must stay in the credits. Written
content: CC BY-SA 4.0. Full terms are in the game's About page.
Masons who improve the game are asked to write to webmaster@stonelodge890.com.
