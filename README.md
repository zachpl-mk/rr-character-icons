# Retro Rewind character icons

PNG exports of the custom character icons included in Retro Rewind 6.13.4, for Discord rich presence.

There are 71 icons: 70 character selection portraits at their original 64×64 resolution and one minimap icon (Daisy Swimwear) at 32×32. No images were enlarged or recreated. The other 53 custom skins have no distinct portrait or minimap icon in this version of the pack and are intentionally omitted so presence can use the base character image.

`manifest.json` records all 124 custom skin slots, their names, source paths within the pack, PNG checksums, and the character author credits supplied by the pack. Those credits identify the pack's character contributors; they are not independently verified icon authorship credits. The six Mii Outfit C driver files are not custom skin slots.

The images come from the Retro Rewind modpack and belong to their respective creators. Exporting and hosting them here does not transfer ownership or relicense the artwork. Thanks to the Retro Rewind team and the original contributors. Thanks also to nerfko for the earlier hosted image URLs and formatted list that inspired this integration; these PNGs were exported directly from the installed pack.

Portraits were decoded from `Character/Portrait/<character>-<slot>-css.tpl` using Wiimm's `wimgt`; `Character/Map/<character>-<slot>.tpl` was used when no portrait existed. Names and contributor credits were read from `Assets/ReplacedAssets.szs/message/CharaRR.bmg`. Character postfixes and slot numbers are kept in the PNG filenames.
