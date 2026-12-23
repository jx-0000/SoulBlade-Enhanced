SOUL BLADE ENHANCED  |  v0.1.0.51  |  PS1 PAL Europe  |  SCES-00577
Original game by Namco
Enhanced by Jinh0r

ENGLISH
Extract the ZIP. Use your own clean, single-track Soul Blade BIN, MODE2/2352.
Check the size and SHA-256 below. Other dumps, even PAL, may differ.
Use an xdelta3-compatible patcher. Select the .xdelta as patch and the
original .bin as source. Save to a NEW file named SoulBlade Enhanced.bin
beside the supplied SoulBlade Enhanced.cue. Keep the original unchanged.
Check the output hash. In DuckStation set CPU RAM to 8 MB (Forced) for
SCES-00577. Use a build supporting this setting. Cold boot the supplied CUE,
without loading an old save state. Allow a few seconds for the first preload.
If patching fails, check the source hash and do not bypass checksum errors.

FRANÇAIS
Décompresse le ZIP. Utilise ton BIN original de Soul Blade, une seule piste
MODE2/2352. Vérifie sa taille et son SHA-256 ci-dessous, même en version PAL.
Dans un outil compatible xdelta3, sélectionne le .xdelta comme patch et le
.bin original comme source. Crée un NOUVEAU fichier SoulBlade Enhanced.bin
à côté du fichier SoulBlade Enhanced.cue fourni. Conserve ton original.
Vérifie le résultat. Dans DuckStation, règle la RAM CPU sur 8 Mo (forcée)
pour SCES-00577. Utilise une version qui propose ce réglage. Lance le CUE
fourni sans reprendre un ancien état instantané. Le premier préchargement
peut prendre quelques secondes. En cas d'erreur, vérifie le BIN d'origine
sans désactiver la vérification des sommes de contrôle.

Manual per-game setting / Réglage manuel du profil SCES-00577.ini
Merge into the existing CPU section / Fusionner dans la section CPU existante
[CPU]
RAMSize = 8MBForced

Optional command / Commande facultative (xdelta3, original named Soul Blade.bin)
xdelta3 -d -s "Soul Blade.bin" "SoulBlade_Enhanced_v0.1.0.51.xdelta" "SoulBlade Enhanced.bin"

SHA-256 | Original BIN (527473632 bytes)
f19599f39559ddd4c15066b86687f66e814aa2919138ba1596adaa1bfd900e7a
SHA-256 | Enhanced BIN (551722752 bytes)
bca0f2d3dc3cc3fa104ce3f97636f16170d4a8a626d3a4bc07bc9e7baf527e63

Windows PowerShell
Get-FileHash "Soul Blade.bin" -Algorithm SHA256
Get-FileHash "SoulBlade Enhanced.bin" -Algorithm SHA256
