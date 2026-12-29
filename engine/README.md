# Moteurs locaux de MEY-ONE (copies figées)

L'appli télécharge ces fichiers à la première utilisation et vérifie leur
empreinte SHA-256 avant de les installer. Ne jamais remplacer un fichier sans
changer aussi son empreinte dans l'appli.

| Fichier | Origine | Licence | SHA-256 |
|---|---|---|---|
| ffmpeg-n9.1-win64-lgpl-shared-2026-12-29.zip | github.com/FFmpeg-Builds/FFmpeg-Builds (ffmpeg-n9.1-latest-win64-lgpl-shared-9.1.zip, pris le 2026-12-29) ; code source : ffmpeg.org | LGPL v3 (LICENSE.txt inclus) | fe70ab6a8081251374aef9503805b6c5e847e34fb6bba8ba97766433379dba38 |
| whisper-bin-x64-b5907.zip | github.com/ggml-org/whisper.cpp, version b5907 | MIT | ecca07b277d943e9b9f4712856a144b857271a6b333104e511e1988e80db582b |
| realesrgan-ncnn-vulkan-20220424-windows.zip | github.com/xinntao/Real-ESRGAN, version v0.2.5.0 | BSD 3 clauses | abc02804e17982a3be33675e4d471e91ea374e65b70167abc09e31acb412802d |

Modèles Whisper (trop gros pour GitHub, plus de 100 Mo) : pris sur
huggingface.co/ggerganov/whisper.cpp à la révision figée
5359861c739e955e79d9a303bcbc70fb988958b1, empreinte vérifiée par l'appli.
