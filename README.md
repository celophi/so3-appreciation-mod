# SO3 Appreciation Mod

Fall in love with Star Ocean: Till the End of Time all over again! For the North American release and the Japanese Director's Cut on the PlayStation 2.

## Please read first

- **Purpose** - This is an unofficial, non-profit mod, made by one fan out of love and respect for Star Ocean: Till the End of Time. It is not connected to Square Enix, tri-Ace or any other rights holder, and it does not claim credit for work that other people put years of effort into. All rights to the game belong to their owners.
- **Getting the game** - The game itself is not included. Please use your own legally obtained copy. I do not endorse or condone piracy or obtaining the game through unofficial means.
- **Support the developers** - If you love this game, or this mod made you curious about it, please buy an official release. An [HD version](https://store.playstation.com/en-us/concept/210465) is available for the PlayStation 4. This mod only works with the PlayStation 2 version.
- **Questions** - Please do not contact Square Enix, tri-Ace or other rights holders about this mod. Use this repository's [Issues](https://github.com/celophi/so3-appreciation-mod/issues) instead.

## Features

### Behind-the-shoulder camera

See the world up close, right behind your character! Press R3 to pick your distance, and look around with the right stick.

<img src="images/camera.gif" width="480" alt="Pressing R3 moves the camera from above to right behind Fayt">

### Free camera

Freeze the moment and fly anywhere you like, even in the middle of a cutscene. Perfect for screenshots! Just hold L2 and press SELECT.

<img src="images/free_camera.gif" width="480" alt="Flying around Fayt in the hotel lobby and finding Sophia">

### Party leader

Enjoy walking around as your favorite character~ Just set the leader in the Formation menu!

<img src="images/leaders.jpg" width="640" alt="All eleven party leaders in the field">

### Costumes

Love a costume? Now you can wear it outside of battle too! Pick one on the Status page.

<img src="images/costumes.jpg" width="640" alt="Some of the costumes">

### Extra outfits

Take Fayt and Sophia out in their holiday clothes or their battle simulator armor, right from the start!

<img src="images/extra_outfits.jpg" width="440" alt="Fayt and Sophia in their extra outfits">

### Idle animations

Put the controller down and watch your characters stretch, think and play with their hair.

<img src="images/idle.gif" width="240" alt="Sophia playing with her hair">

### Prettier scenery

Softer light on faces, skies where there used to be black, and no more walls blocking your view.

<img src="images/scenery.jpg" width="640" alt="The Mountains of Barr before and after">

### Welch joins the party!

Yes, really! (I know, this is what you've all been waiting for right?) Fight side by side with everyone's favorite guild receptionist, with her own voice, portraits, stats and spells. Swap her in with triangle in the Replace menu.

<img src="images/welch_battle.gif" width="480" alt="Welch winning a battle">

### Co-op battles

Battles are more fun with a friend! Plug in a second controller, and they can play one of your party members. It's off by default, so turn it on first.

## Co-op battles

To play together:

1. Plug in a second controller.
2. Open the Config menu and turn on "Co-op Battles" at the end of the list.
3. Start a battle with at least two characters.

Player 1 has a blue sign above their character, and player 2 has an orange one. Both use the same buttons, and L1 and R1 change to a character that nobody is playing. Both can also open the battle menu, which pauses the battle for everyone.

You can unplug the second controller at any time, and the battle goes on for one player. Only battles are for two players, so player 1 still does the walking around.

## Welch

Welch works by temporarily taking the place of one of the optional characters. That can be Nel, Albel, Roger, Peppita, Adray or Mirage.

To swap her in:

1. Open the menu and go to Tactics, then Replace.
2. Put the cursor on the character you want to swap out.
3. Press triangle.

<img src="images/welch_replace.gif" width="480" alt="Swapping Mirage for Welch in the Replace menu">

To get that character back, do the same thing on Welch. You can swap as many times as you want, but she can only replace one person at a time.

Swapping doesn't erase anyone. Welch has her own level, equipment and skills, and the character she replaced will still have theirs when they come back. Just keep in mind that whoever is swapped out doesn't get any experience.

The first time you use her, she starts with the same experience as the character you swapped out, and some skill points to spend. That only happens once, so if you want her to start at a high level, pick someone who's already at a high level.

You can save like normal. The save list and the story will still show the character she replaced, so don't worry if you don't see her there.

<img src="images/welch_status.jpg" width="480" alt="Welch on the Status page">

Welch fights like Sophia, but she also has a battle move of her own: "50 Million Fol"! She already knows it, so just put it on a button like any other battle skill.

## How to install

> [!WARNING]
> **Back up your ISOs before you patch them!** Delta Patcher changes the file you give it, and there is no undo. Keep an untouched copy of both discs somewhere safe. You'll also need them for future updates, because new patches only work on the original ISO and not on one that's already patched.

You need an ISO of your own game discs. The patches only work with the versions in this list, and the mod has two patches for each release because the game has two discs. Please patch both.

| Your disc | Patch | MD5 of the original ISO |
| --- | --- | --- |
| North America, disc 1 | `SO3-Appreciation-Mod-US-SLUS-20488-disc1.xdelta` | `1c75444663a84d71d5a89e678eff5aed` |
| North America, disc 2 | `SO3-Appreciation-Mod-US-SLUS-20891-disc2.xdelta` | `de739cfbdbed8cb1095bbd456fedaffc` |
| Japanese Director's Cut, disc 1 | `SO3-Appreciation-Mod-JP-SLPM-65438-disc1.xdelta` | `a10510197fddabeab721ccdcf177d634` |
| Japanese Director's Cut, disc 2 | `SO3-Appreciation-Mod-JP-SLPM-65438-disc2.xdelta` | `209ac9e271595451b16e1b10ea954f8e` |

1. Download the two patches for your version from the [Releases](https://github.com/celophi/so3-appreciation-mod/releases) page.
2. Make a copy of your ISO, and only patch the copy.
3. Get [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher/releases) (Windows, Mac and Linux). You need version 3.1.5 or newer, because older ones can't handle files this big.
4. Choose the copy as the original file, choose the matching patch, and press "Apply patch".
5. Do the same with the other disc, and play!

If you prefer the command line, `xdelta3` works too, and it leaves your original alone:

```sh
xdelta3 -d -s original.iso patch.xdelta patched.iso
```

If you get an error that says it's not the right file, your ISO is probably a different version, or the patch is for the other disc. You can compare its MD5 with the list above. The ISO also can't be compressed (like CHD or CSO), so convert it back first.

I mostly test this in the PCSX2 emulator. It also runs on a real PlayStation 2 with Open PS2 Loader, but you need to turn on **Mode 6** in the game's compatibility settings, or the screen stays black after the PlayStation 2 logo. If you use save states, please don't load old ones from before the mod, because they bring the old game code back. Memory card saves still load, but please read the next part first.

## Protect your saves

This mod is experimental, and bugs are entirely possible. Please take a moment to keep your saves safe before you play!

- **Make a backup:** Copy your save files first, or use a separate memory card just for this mod.
- **Start a new game:** This matters most if you plan to use Welch. Please don't bring her into an existing save that you care about.
- **Found a bug?** Don't hesitate to open an [issue](https://github.com/celophi/so3-appreciation-mod/issues)! It helps a lot if you say which version you're playing, where you were and what you were doing.

> **Before you play a save without the mod:** swap Welch out first, so the character she replaced comes back.

## Notes

- **Skies:** The original camera never looks up in many places, so the game has no sky there, only black. The new cameras can see those spots, so I filled in the sky in some areas by reusing art from the game. It's not perfect, so please understand if something looks a little off.
- **Welch's voice:** Her battle lines are taken from dialogue that's already in the game. I may not have always made the best choices, but I did try my best!
- **Welch actions:** Apart from "50 Million Fol", Welch still fights with Sophia's moves and spells. This is new and experimental, and I hope to give her more of her own.

If you have ideas for making either of these better, please share them in the [Issues](https://github.com/celophi/so3-appreciation-mod/issues). I can't promise everything, but if it's within reach, I'd be happy to try.

## Thank you

I made this mod for fun, because I really like this game. So many years later, I still love it just as much.

To everyone at Square Enix and tri-Ace who worked on Star Ocean: Till the End of Time: thank you for working so hard on it, and for giving us these characters and their world. I really appreciate it!

## License

© 2026 Christopher Harris (celophi). The `.xdelta` patches are licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/). The full text is in [LICENSE](LICENSE).

- You may download the patches and apply them to your own legally dumped ISO for personal use.
- You may share the original, unmodified patches for non-commercial purposes, as long as you give credit.
- Commercial use is not permitted.
- Sharing modified versions is not permitted. That includes putting any part of this mod into other projects, such as recompilations or ports.

This license only covers the original work I made for this mod. All original game code and assets remain the property of their respective rights holders.
