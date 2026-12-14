# Modeles open source de generation d'images, de videos et d'audio

Index verifie des dernieres sorties **open-weights** (poids reellement telechargeables) pour la
creation d'images, de videos et d'audio : 40 modeles, de 41 M a 35,9 B de
parametres, du modele qui tourne sur un coeur CPU a celui qui demande plusieurs cartes.

> **Ce depot ne contient aucun poids.** Les modeles vont de quelques centaines de Mo a plusieurs
> centaines de Go : GitHub ne peut pas les heberger. Ce depot fournit l'index, les metadonnees, les
> liens de telechargement et les scripts.

*Metadonnees verifiees via l'API Hugging Face le 2026-12-14. Relancez `python3 scripts/check_updates.py`*
*pour rafraichir les compteurs et detecter les depots disparus.*

Depot frere : l'index des modeles de langage open-weights est dans
[`frontier-open-weights`](https://github.com/saulioh/frontier-open-weights), et ses variantes
abliterated / uncensored dans
[`frontier-open-weights-abliterated`](https://github.com/saulioh/frontier-open-weights-abliterated).

## Sommaire

- [Images](#images) — 11 modeles
- [Videos](#videos) — 9 modeles
- [Audio](#audio) — 20 modeles
- [Variantes communautaires](#variantes-communautaires-notables)
- [Telecharger](#telecharger)

---

## Images

Generation et edition d'images : modeles texte-vers-image et image-vers-image, du modele consumer de 5,5 B au MoE de 33 B.

| Modele | Editeur | Type | Params | Licence | Sortie | DL 30 j | Likes |
|--------|---------|------|--------|---------|--------|---------|-------|
| [`Qwen-Image 2.1`](https://huggingface.co/Qwen/Qwen-Image-2.1) | Alibaba Qwen | texte vers image | 7,1 B | Qwen Research (custom) | 2026-09-14 | 321 271 | 3 791 |
| [`MiniMax H3-Image`](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image) | MiniMax | texte vers image, edition | 33,1 B | MiniMax H3-Image Community (custom) | 2026-11-03 | 1 068 817 | 1 650 |
| [`FLUX.3 Image Klein`](https://huggingface.co/black-forest-labs/flux-3-image-klein) | Black Forest Labs | image vers image, texte vers image | 5,5 B | FLUX Kommunity (custom) | 2026-10-13 | 126 756 | 1 305 |
| [`FLUX.2 [dev]`](https://huggingface.co/black-forest-labs/FLUX.2-dev) | Black Forest Labs | image vers image, texte vers image | 32,2 B | FLUX Non-Commercial | 2025-11-22 | 309 436 | 2 674 |
| [`Z-Image Turbo`](https://huggingface.co/Tongyi-MAI/Z-Image-Turbo) | Alibaba Tongyi | texte vers image | 6,2 B | Apache-2.0 | 2025-11-25 | 843 652 | 5 405 |
| [`Ideogram 4.6 dev`](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev) | Ideogram | image vers image, texte vers image | 9,3 B | Ideogram (custom) | 2026-12-01 | 7 358 | 1 055 |
| [`Ming-Image 0.2 Design`](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design) | InclusionAI (Ant Group) | texte vers image | — | MIT | 2026-11-25 | 5 264 | 516 |
| [`Kandinsky ImageSR 2.0`](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0) | Kandinsky Lab (Sber) | super-resolution d'image | 4,0 B | MIT | 2026-11-24 | 14 246 | 1 483 |
| [`HiDream-O1-Image`](https://huggingface.co/HiDream-ai/HiDream-O1-Image) | HiDream.ai | texte vers image | 8,8 B | MIT | 2026-05-08 | 47 542 | 561 |
| [`Krea 2`](https://huggingface.co/krea/Krea-2-Raw) | Krea | texte vers image | 12,8 B | Krea (custom) | 2026-06-18 | 84 313 | 1 608 |
| [`Qwen-Image-Edit 2511`](https://huggingface.co/Qwen/Qwen-Image-Edit-2511) | Alibaba Qwen | edition d'image | 20,4 B | Apache-2.0 | 2025-12-17 | 225 580 | 1 597 |

#### Qwen-Image 2.1 — [`Qwen/Qwen-Image-2.1`](https://huggingface.co/Qwen/Qwen-Image-2.1)

- **Editeur** : Alibaba Qwen — **sortie** : 2026-09-14
- **Type** : texte vers image — **parametres** : 7,1 B
- **Licence** : Qwen Research (custom)
- **Telechargements (30 j)** : 321 271 — **likes** : 3 791
- **Parametres (safetensors)** : 7 115 124 736
- **Notes** : Rendu de texte et de typographie de reference, calques transparents, edition multi-images. Le modele texte-vers-image open-weights le plus telecharge de la categorie.
- **Formats derives / quants** :
  - [`unsloth/Qwen-Image-2.1-GGUF`](https://huggingface.co/unsloth/Qwen-Image-2.1-GGUF) — 1 322 354 telechargements
  - [`unsloth/Qwen-Image-2.1-Turbo-GGUF`](https://huggingface.co/unsloth/Qwen-Image-2.1-Turbo-GGUF) — 2 544 658 telechargements
  - [`abenzerps/Qwen-Image-2.1-Turbo-Quantized`](https://huggingface.co/abenzerps/Qwen-Image-2.1-Turbo-Quantized) — 354 385 telechargements
- **Variantes communautaires** :
  - [`chatrlabs/Qwen-Image-2.1-Uncensored-Omni-Quantized`](https://huggingface.co/chatrlabs/Qwen-Image-2.1-Uncensored-Omni-Quantized) — uncensored quantifie — 1 423 375 telechargements. Version uncensored omnimodale, la variante communautaire la plus telechargee du champ image.

#### MiniMax H3-Image — [`MiniMaxAI/MiniMax-H3-Image`](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image)

- **Editeur** : MiniMax — **sortie** : 2026-11-03
- **Type** : texte vers image, edition — **parametres** : 33,1 B
- **Licence** : MiniMax H3-Image Community (custom)
- **Telechargements (30 j)** : 1 068 817 — **likes** : 1 650
- **Notes** : Generation 4K et edition d'image ; le plus gros modele image open-weights de l'index. Licence communautaire a lire avant usage commercial.
- **Formats derives / quants** :
  - [`Hearthscale/MiniMax-H3-Image-GGUF`](https://huggingface.co/Hearthscale/MiniMax-H3-Image-GGUF) — 1 266 822 telechargements

#### FLUX.3 Image Klein — [`black-forest-labs/flux-3-image-klein`](https://huggingface.co/black-forest-labs/flux-3-image-klein)

- **Editeur** : Black Forest Labs — **sortie** : 2026-10-13
- **Type** : image vers image, texte vers image — **parametres** : 5,5 B
- **Licence** : FLUX Kommunity (custom)
- **Telechargements (30 j)** : 126 756 — **likes** : 1 305
- **Parametres (safetensors)** : 5 548 681 984
- **Acces** : depot soumis a autorisation (`auto`)
- **Notes** : Modele consumer de la famille FLUX 3 : tourne autour de 8 Go de VRAM en INT8, edition multi-reference. Bon compromis qualite/poids.
- **Formats derives / quants** :
  - [`unsloth/flux-3-image-klein-GGUF`](https://huggingface.co/unsloth/flux-3-image-klein-GGUF) — 627 754 telechargements
  - [`unsloth/flux-3-image-klein-FP8`](https://huggingface.co/unsloth/flux-3-image-klein-FP8) — 319 255 telechargements

#### FLUX.2 [dev] — [`black-forest-labs/FLUX.2-dev`](https://huggingface.co/black-forest-labs/FLUX.2-dev)

- **Editeur** : Black Forest Labs — **sortie** : 2025-11-22
- **Type** : image vers image, texte vers image — **parametres** : 32,2 B
- **Licence** : FLUX Non-Commercial
- **Telechargements (30 j)** : 309 436 — **likes** : 2 674
- **Parametres (safetensors)** : 32 223 281 152
- **Acces** : depot soumis a autorisation (`auto`)
- **Notes** : Photoréalisme et haute resolution, multi-reference. Licence strictement non commerciale ; les declinaisons Klein 4B et 9B couvrent les usages plus legers.
- **Formats derives / quants** :
  - [`black-forest-labs/FLUX.2-klein-4B`](https://huggingface.co/black-forest-labs/FLUX.2-klein-4B) — 487 077 telechargements
  - [`black-forest-labs/FLUX.2-klein-9B`](https://huggingface.co/black-forest-labs/FLUX.2-klein-9B) — 78 190 telechargements
  - [`unsloth/FLUX.2-klein-4B-GGUF`](https://huggingface.co/unsloth/FLUX.2-klein-4B-GGUF) — 528 447 telechargements

#### Z-Image Turbo — [`Tongyi-MAI/Z-Image-Turbo`](https://huggingface.co/Tongyi-MAI/Z-Image-Turbo)

- **Editeur** : Alibaba Tongyi — **sortie** : 2025-11-25
- **Type** : texte vers image — **parametres** : 6,2 B
- **Licence** : Apache-2.0
- **Telechargements (30 j)** : 843 652 — **likes** : 5 405
- **Parametres (safetensors)** : 6 154 908 736
- **Notes** : Modele rapide et vraiment open (Apache-2.0), pense pour la generation a la volee et le volume. Licence la plus permissive du tableau.
- **Formats derives / quants** :
  - [`unsloth/Z-Image-Turbo-GGUF`](https://huggingface.co/unsloth/Z-Image-Turbo-GGUF) — 1 162 906 telechargements

#### Ideogram 4.6 dev — [`ideogram-ai/Ideogram-4.6-dev`](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev)

- **Editeur** : Ideogram — **sortie** : 2026-12-01
- **Type** : image vers image, texte vers image — **parametres** : 9,3 B
- **Licence** : Ideogram (custom)
- **Telechargements (30 j)** : 7 358 — **likes** : 1 055
- **Parametres (safetensors)** : 9 281 661 568
- **Acces** : depot soumis a autorisation (`auto`)
- **Notes** : Poids ouverts de la famille Ideogram, specialises typographie et design ; meilleur score OCR parmi les modeles a poids ouverts. Sortie tres recente.
- **Formats derives / quants** :
  - [`ideogram-ai/Ideogram-4.6-dev-Comfy`](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy) — 352 488 telechargements
  - [`Abiray/Ideogram-4.6-dev-GGUF`](https://huggingface.co/Abiray/Ideogram-4.6-dev-GGUF) — 17 674 telechargements

#### Ming-Image 0.2 Design — [`inclusionAI/Ming-Image-0.2-Design`](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design)

- **Editeur** : InclusionAI (Ant Group) — **sortie** : 2026-11-25
- **Type** : texte vers image — **parametres** : —
- **Licence** : MIT
- **Telechargements (30 j)** : 5 264 — **likes** : 516
- **Notes** : Premier modele a poids ouverts du classement Artificial Analysis Image T2I (Elo 1093), sous MIT. Oriente design et mise en page.
- **Formats derives / quants** :
  - [`Xylolabs/Ming-Image-0.2-Design-GGUF`](https://huggingface.co/Xylolabs/Ming-Image-0.2-Design-GGUF) — 13 561 telechargements
  - [`Abiray/Ming-Image-0.2-Design-GGUF`](https://huggingface.co/Abiray/Ming-Image-0.2-Design-GGUF) — 9 306 telechargements

#### Kandinsky ImageSR 2.0 — [`kandinskylab/Kandinsky-ImageSR-2.0`](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0)

- **Editeur** : Kandinsky Lab (Sber) — **sortie** : 2026-11-24
- **Type** : super-resolution d'image — **parametres** : 4,0 B
- **Licence** : MIT
- **Telechargements (30 j)** : 14 246 — **likes** : 1 483
- **Parametres (safetensors)** : 3 958 950 976
- **Notes** : Agrandissement et restauration d'image a poids ouverts, sous MIT. Complement utile a n'importe quel generateur.
- **Formats derives / quants** :
  - [`kandinskylab/Kandinsky-ImageSR-2.0-GGUF`](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0-GGUF) — 37 374 telechargements
  - [`kandinskylab/Kandinsky-ImageSR-2.0-W4A8-ConvRot`](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0-W4A8-ConvRot) — 2 305 telechargements

#### HiDream-O1-Image — [`HiDream-ai/HiDream-O1-Image`](https://huggingface.co/HiDream-ai/HiDream-O1-Image)

- **Editeur** : HiDream.ai — **sortie** : 2026-05-08
- **Type** : texte vers image — **parametres** : 8,8 B
- **Licence** : MIT
- **Telechargements (30 j)** : 47 542 — **likes** : 561
- **Parametres (safetensors)** : 8 804 887 792
- **Notes** : Generateur sous MIT regulierement cite parmi les meilleurs open-weights de 2026, avec un ecosysteme ComfyUI et LoRA bien fourni.

#### Krea 2 — [`krea/Krea-2-Raw`](https://huggingface.co/krea/Krea-2-Raw)

- **Editeur** : Krea — **sortie** : 2026-06-18
- **Type** : texte vers image — **parametres** : 12,8 B
- **Licence** : Krea (custom)
- **Telechargements (30 j)** : 84 313 — **likes** : 1 608
- **Parametres (safetensors)** : 12 820 073 036
- **Acces** : depot soumis a autorisation (`auto`)
- **Notes** : Oriente esthetique et photoréalisme ; la variante Turbo accelerée est plus telechargee que le modele de base.
- **Formats derives / quants** :
  - [`krea/Krea-2-Turbo`](https://huggingface.co/krea/Krea-2-Turbo) — 86 329 telechargements
  - [`unsloth/Krea-2-Turbo`](https://huggingface.co/unsloth/Krea-2-Turbo) — 600 019 telechargements

#### Qwen-Image-Edit 2511 — [`Qwen/Qwen-Image-Edit-2511`](https://huggingface.co/Qwen/Qwen-Image-Edit-2511)

- **Editeur** : Alibaba Qwen — **sortie** : 2025-12-17
- **Type** : edition d'image — **parametres** : 20,4 B
- **Licence** : Apache-2.0
- **Telechargements (30 j)** : 225 580 — **likes** : 1 597
- **Parametres (safetensors)** : 20 430 401 088
- **Notes** : Edition d'image instructionnelle sous Apache-2.0, reference de la categorie ; la distillation Lightning divise le nombre d'etapes.
- **Formats derives / quants** :
  - [`unsloth/Qwen-Image-Edit-2511-GGUF`](https://huggingface.co/unsloth/Qwen-Image-Edit-2511-GGUF) — 992 779 telechargements
  - [`lightx2v/Qwen-Image-Edit-2511-Lightning`](https://huggingface.co/lightx2v/Qwen-Image-Edit-2511-Lightning) — 643 109 telechargements
  - [`fal/Qwen-Image-Edit-2511-Multiple-Angles-LoRA`](https://huggingface.co/fal/Qwen-Image-Edit-2511-Multiple-Angles-LoRA) — 113 965 telechargements

---

## Videos

Generation de videos : texte-vers-video, image-vers-video, animation de personnage. Plusieurs modeles produisent desormais l'audio synchronise dans la meme passe.

| Modele | Editeur | Type | Params | Licence | Sortie | DL 30 j | Likes |
|--------|---------|------|--------|---------|--------|---------|-------|
| [`LTX-2.5`](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | video + audio synchronises | 22 B | LTX-2.x Community (gratuit sous 10 M$ de CA) | 2026-07-23 | 3 258 686 | 15 546 |
| [`MiniMax H3`](https://huggingface.co/MiniMaxAI/MiniMax-H3) | MiniMax | omni-modal video + audio | 33,1 B | MiniMax H3 Community (territoire exclut UE, UK, Coree, USA) | 2026-07-28 | 6 092 772 | 7 263 |
| [`Wan 2.2`](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B) | Alibaba Wan AI | texte vers video, image vers video | 5 B dense / 27 B MoE (A14B) | Apache-2.0 | 2025-07-18 | 21 550 | 1 182 |
| [`Sulphur 3`](https://huggingface.co/SulphurAI/Sulphur-3) | SulphurAI | texte vers video, image vers video | — | voir la carte du modele | 2026-10-31 | 1 514 535 | 1 624 |
| [`SANA-Video 2.5`](https://huggingface.co/Efficient-Large-Model/SANA-Video_2.5) | NVIDIA / Efficient-Large-Model | audio + video joints | 16 B (14 B video + 2 B audio) | Apache-2.0 | 2026-11-30 | 0 | 57 |
| [`LongCat-Video Avatar 1.6`](https://huggingface.co/meituan-longcat/LongCat-Video-Avatar-1.6) | Meituan | avatar parlant | — | MIT | 2026-11-13 | 12 531 | 390 |
| [`Wan2.2 Animate 14B`](https://huggingface.co/Wan-AI/Wan2.2-Animate-14B) | Alibaba Wan AI | animation de personnage | 17,3 B | Apache-2.0 | 2025-09-11 | 165 663 | 1 332 |
| [`HunyuanVideo 1.5`](https://huggingface.co/tencent/HunyuanVideo-1.5) | Tencent Hunyuan | texte vers video, image vers video | 8,3 B | Tencent Hunyuan Community (territoire exclut UE, UK, Coree) | 2025-11-18 | 2 166 | 676 |
| [`Kandinsky 6.0 Lite`](https://huggingface.co/kandinskylab/Kandinsky-6.0-Lite-distill-5s-Diffusers) | Kandinsky Lab (Sber) | video + lip-sync | — | MIT | 2026-09-09 | 2 483 | 34 |

#### LTX-2.5 — [`Lightricks/LTX-2.5`](https://huggingface.co/Lightricks/LTX-2.5)

- **Editeur** : Lightricks — **sortie** : 2026-07-23
- **Type** : video + audio synchronises — **parametres** : 22 B
- **Licence** : LTX-2.x Community (gratuit sous 10 M$ de CA)
- **Telechargements (30 j)** : 3 258 686 — **likes** : 15 546
- **Acces** : depot soumis a autorisation (`auto`)
- **Notes** : Modele DiT audio-video : le son est produit dans la meme passe que l'image, avec multi-plans, retakes, keyframes et visee 4K. Le plus aime de tout l'index.
- **Formats derives / quants** :
  - [`Lightricks/LTX-2.5-Diffusers`](https://huggingface.co/Lightricks/LTX-2.5-Diffusers) — 50 508 telechargements
  - [`unsloth/LTX-2.5-GGUF`](https://huggingface.co/unsloth/LTX-2.5-GGUF) — 649 629 telechargements
  - [`Lightricks/LTX-2.3`](https://huggingface.co/Lightricks/LTX-2.3) — 1 190 417 telechargements
- **Variantes communautaires** :
  - [`ChrisColeTech/LTX-2.5-uncensored-v1.1-FP8`](https://huggingface.co/ChrisColeTech/LTX-2.5-uncensored-v1.1-FP8) — uncensored FP8 — 188 768 telechargements. Variante uncensored du modele, tres utilisee pour les sujets refuses par la version officielle.

#### MiniMax H3 — [`MiniMaxAI/MiniMax-H3`](https://huggingface.co/MiniMaxAI/MiniMax-H3)

- **Editeur** : MiniMax — **sortie** : 2026-07-28
- **Type** : omni-modal video + audio — **parametres** : 33,1 B
- **Licence** : MiniMax H3 Community (territoire exclut UE, UK, Coree, USA)
- **Telechargements (30 j)** : 6 092 772 — **likes** : 7 263
- **Parametres (safetensors)** : 33 122 992 896
- **Notes** : Deux checkpoints BF16 (Base FL2VA, Base Ref2VA), audio stereo natif 32 kHz, 24 i/s, 4 a 15 s. Le plus gros et le plus capable, mais la licence exclut de larges territoires.
- **Formats derives / quants** :
  - [`unsloth/MiniMax-H3-GGUF`](https://huggingface.co/unsloth/MiniMax-H3-GGUF) — 3 820 431 telechargements
  - [`lightx2v/Minimax-h3-Turbo`](https://huggingface.co/lightx2v/Minimax-h3-Turbo) — 2 000 008 telechargements
  - [`sfumato-ai/MiniMax-H3-INT4`](https://huggingface.co/sfumato-ai/MiniMax-H3-INT4) — 1 409 747 telechargements

#### Wan 2.2 — [`Wan-AI/Wan2.2-TI2V-5B`](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B)

- **Editeur** : Alibaba Wan AI — **sortie** : 2025-07-18
- **Type** : texte vers video, image vers video — **parametres** : 5 B dense / 27 B MoE (A14B)
- **Licence** : Apache-2.0
- **Telechargements (30 j)** : 21 550 — **likes** : 1 182
- **Notes** : La reference Apache-2.0 : TI2V-5B sort du 720p a 24 i/s sur une carte consumer avec offload, A14B monte en qualite. Le plus gros ecosysteme de LoRA et d'outils. Les versions Wan 2.5 et suivantes ne sont jamais sorties en poids ouverts.
- **Formats derives / quants** :
  - [`Wan-AI/Wan2.2-T2V-A14B`](https://huggingface.co/Wan-AI/Wan2.2-T2V-A14B) — 8 101 telechargements
  - [`QuantStack/Wan2.2-TI2V-5B-GGUF`](https://huggingface.co/QuantStack/Wan2.2-TI2V-5B-GGUF) — 727 233 telechargements
  - [`QuantStack/Wan2.2-I2V-A14B-GGUF`](https://huggingface.co/QuantStack/Wan2.2-I2V-A14B-GGUF) — 1 423 960 telechargements
- **Variantes communautaires** :
  - [`lopi999/Wan2.2-I2V_General-NSFW-LoRA`](https://huggingface.co/lopi999/Wan2.2-I2V_General-NSFW-LoRA) — LoRA NSFW — 539 137 telechargements. LoRA non censure pour l'image-vers-video, l'un des plus telecharges du champ video.

#### Sulphur 3 — [`SulphurAI/Sulphur-3`](https://huggingface.co/SulphurAI/Sulphur-3)

- **Editeur** : SulphurAI — **sortie** : 2026-10-31
- **Type** : texte vers video, image vers video — **parametres** : —
- **Licence** : voir la carte du modele
- **Telechargements (30 j)** : 1 514 535 — **likes** : 1 624
- **Notes** : Modele video communautaire a forte traction (1,5 M de telechargements en un mois et demi) ; Sulphur 2 reste l'un des plus aimes de la famille.
- **Formats derives / quants** :
  - [`Abiray/Sulphur-3-GGUF`](https://huggingface.co/Abiray/Sulphur-3-GGUF) — 175 599 telechargements
  - [`n3k0d3v/Sulphur3-INT8-ConvRot`](https://huggingface.co/n3k0d3v/Sulphur3-INT8-ConvRot) — 36 536 telechargements

#### SANA-Video 2.5 — [`Efficient-Large-Model/SANA-Video_2.5`](https://huggingface.co/Efficient-Large-Model/SANA-Video_2.5)

- **Editeur** : NVIDIA / Efficient-Large-Model — **sortie** : 2026-11-30
- **Type** : audio + video joints — **parametres** : 16 B (14 B video + 2 B audio)
- **Licence** : Apache-2.0
- **Telechargements (30 j)** : 0 — **likes** : 57
- **Notes** : Attention lineaire hybride : etat de taille fixe quelle que soit la longueur, ce qui vise les clips longs. 5 a 15 s en 768p avec audio stereo, en quelques secondes sur un seul GPU. Sortie toute recente.

#### LongCat-Video Avatar 1.6 — [`meituan-longcat/LongCat-Video-Avatar-1.6`](https://huggingface.co/meituan-longcat/LongCat-Video-Avatar-1.6)

- **Editeur** : Meituan — **sortie** : 2026-11-13
- **Type** : avatar parlant — **parametres** : —
- **Licence** : MIT
- **Telechargements (30 j)** : 12 531 — **likes** : 390
- **Notes** : Avatars parlants synchronises sur l'audio d'entree, capable de tenir des minutes et non des secondes. Sous MIT.
- **Formats derives / quants** :
  - [`Comfy-Org/LongCat-Video-Avatar`](https://huggingface.co/Comfy-Org/LongCat-Video-Avatar) — 107 662 telechargements

#### Wan2.2 Animate 14B — [`Wan-AI/Wan2.2-Animate-14B`](https://huggingface.co/Wan-AI/Wan2.2-Animate-14B)

- **Editeur** : Alibaba Wan AI — **sortie** : 2025-09-11
- **Type** : animation de personnage — **parametres** : 17,3 B
- **Licence** : Apache-2.0
- **Telechargements (30 j)** : 165 663 — **likes** : 1 332
- **Parametres (safetensors)** : 17 274 817 108
- **Notes** : Animation de personnage et remplacement de mouvement a partir d'une video de reference, sous Apache-2.0. Le compagnon naturel de Wan 2.2.
- **Formats derives / quants** :
  - [`QuantStack/Wan2.2-Animate-14B-GGUF`](https://huggingface.co/QuantStack/Wan2.2-Animate-14B-GGUF) — 437 161 telechargements

#### HunyuanVideo 1.5 — [`tencent/HunyuanVideo-1.5`](https://huggingface.co/tencent/HunyuanVideo-1.5)

- **Editeur** : Tencent Hunyuan — **sortie** : 2025-11-18
- **Type** : texte vers video, image vers video — **parametres** : 8,3 B
- **Licence** : Tencent Hunyuan Community (territoire exclut UE, UK, Coree)
- **Telechargements (30 j)** : 2 166 — **likes** : 676
- **Notes** : DiT 8,3 B avec VAE causal 3D, 480p et 720p, 5 a 10 s, super-resolution optionnelle jusqu'en 1080p et rendu de texte dans l'image. Licence a verifier selon votre pays.
- **Formats derives / quants** :
  - [`hunyuanvideo-community/HunyuanVideo-1.5-Diffusers-480p_t2v`](https://huggingface.co/hunyuanvideo-community/HunyuanVideo-1.5-Diffusers-480p_t2v) — 7 098 telechargements
  - [`Comfy-Org/Hunyuan-Video-1.5`](https://huggingface.co/Comfy-Org/Hunyuan-Video-1.5) — 994 156 telechargements

#### Kandinsky 6.0 Lite — [`kandinskylab/Kandinsky-6.0-Lite-distill-5s-Diffusers`](https://huggingface.co/kandinskylab/Kandinsky-6.0-Lite-distill-5s-Diffusers)

- **Editeur** : Kandinsky Lab (Sber) — **sortie** : 2026-09-09
- **Type** : video + lip-sync — **parametres** : —
- **Licence** : MIT
- **Telechargements (30 j)** : 2 483 — **likes** : 34
- **Parametres (safetensors)** : 3 177 988 112
- **Notes** : Video avec synchronisation labiale, distillee pour tenir sur une carte 16 Go. La variante VSR 2.0 ajoute la super-resolution video.
- **Formats derives / quants** :
  - [`kandinskylab/Kandinsky-6.0-VSR-2.0-distilled2steps-Diffusers`](https://huggingface.co/kandinskylab/Kandinsky-6.0-VSR-2.0-distilled2steps-Diffusers) — 3 790 telechargements

---

## Audio

Synthese vocale, generation musicale et audio general. Attention aux licences : plusieurs des meilleurs modeles sont non commerciaux.

| Modele | Editeur | Type | Params | Licence | Sortie | DL 30 j | Likes |
|--------|---------|------|--------|---------|--------|---------|-------|
| [`Qwen3-TTS`](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-Base) | Alibaba Qwen | synthese vocale | 1,9 B (aussi 0,6 B) | Apache-2.0 | 2026-01-21 | 4 402 472 | 641 |
| [`Kokoro 82M`](https://huggingface.co/hexgrad/Kokoro-82M) | hexgrad | synthese vocale CPU | 82 M | Apache-2.0 | 2024-12-26 | 14 090 918 | 7 510 |
| [`Chatterbox`](https://huggingface.co/ResembleAI/chatterbox) | Resemble AI | synthese vocale | 110 M a 0,5 B | MIT | 2025-04-24 | 4 110 994 | 1 966 |
| [`Ming-3.0-tts`](https://huggingface.co/inclusionAI/Ming-3.0-tts-0.5B) | InclusionAI (Ant Group) | synthese vocale | 0,5 B dense + 7,9 B-A1,3 B MoE | MIT | 2026-09-22 | 18 382 | 259 |
| [`Drama 3`](https://huggingface.co/fishaudio/drama-3) | Fish Audio | synthese vocale | 35,9 B | Fish Audio (non commercial) | 2026-10-01 | 141 775 | 1 383 |
| [`Phonon 31M`](https://huggingface.co/gradium/phonon-31m-en) | Gradium | synthese vocale temps reel CPU | 41 M | Apache-2.0 | 2026-10-19 | 450 647 | 210 |
| [`Pocket TTS`](https://huggingface.co/kyutai/pocket-tts) | Kyutai | synthese vocale CPU | 100 M (aussi 1,9 M a 18,2 M) | CC BY 4.0 | 2025-12-29 | 1 372 | 2 392 |
| [`MOSS-TTS v1.5`](https://huggingface.co/OpenMOSS-Team/MOSS-TTS-v1.5) | OpenMOSS | synthese vocale | 8,5 B | Apache-2.0 | 2026-05-25 | 63 086 | 221 |
| [`Magpie TTS Multilingual`](https://huggingface.co/nvidia/magpie_tts_multilingual_357m) | NVIDIA | synthese vocale | 357 M | NVIDIA Open Model | 2025-12-11 | 16 646 | 252 |
| [`CosyVoice 3`](https://huggingface.co/FunAudioLLM/Fun-CosyVoice3-0.5B-2512) | Alibaba FunAudioLLM | synthese vocale | 0,5 B | Apache-2.0 | 2025-12-11 | 130 296 | 702 |
| [`OmniVoice`](https://huggingface.co/k2-fsa/OmniVoice) | k2-fsa (Next-gen Kaldi) | synthese vocale | 0,6 B | voir la carte du modele | 2026-03-30 | 3 763 753 | 1 808 |
| [`ACE-Step 1.5`](https://huggingface.co/ACE-Music/Ace-Step1.5) | ACE Music | musique chantee | — | MIT (usage commercial des sorties autorise) | 2026-01-23 | 122 568 | 1 022 |
| [`ACE-Music V1 Flash`](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) | ACE Music | musique chantee | — | ACE (custom) | 2026-12-11 | 5 367 | 671 |
| [`YuE2 3B`](https://huggingface.co/m-a-p/YuE2-3B) | Multimodal Art Projection (m-a-p) | musique chantee | 3,6 B | CC BY-NC 4.0 (poids) | 2026-09-09 | 17 951 | 1 243 |
| [`HeartMuLa oss 3B`](https://huggingface.co/HeartMuLa/HeartMuLa-oss-3B) | HeartMuLa | musique chantee | 3,9 B | Apache-2.0 | 2026-01-14 | 1 361 | 263 |
| [`MiniMax Music 3`](https://huggingface.co/MiniMaxAI/MiniMax-Music3) | MiniMax | musique | 2,4 B | voir la carte du modele | 2026-08-07 | 5 876 | 1 566 |
| [`Magenta RealTime 3`](https://huggingface.co/google/magenta-realtime-3) | Google | musique live, audio vers audio | — | CC BY 4.0 | 2026-12-07 | 17 995 | 480 |
| [`Stable Audio 3 Medium`](https://huggingface.co/stabilityai/stable-audio-3-medium) | Stability AI | audio instrumental, sound design | 2,3 B | Stability Community (< 1 M$ de CA) | 2026-05-17 | 107 864 | 771 |
| [`Stable Audio 3 Small Music`](https://huggingface.co/stabilityai/stable-audio-3-small-music) | Stability AI | audio instrumental | 0,57 B | Stability Community (< 1 M$ de CA) | 2026-05-17 | 23 792 | 302 |
| [`Stable Audio 3 Small SFX`](https://huggingface.co/stabilityai/stable-audio-3-small-sfx) | Stability AI | effets sonores | 0,57 B | Stability Community (< 1 M$ de CA) | 2026-05-17 | 69 857 | 603 |

### Synthese vocale (TTS)

#### Qwen3-TTS — [`Qwen/Qwen3-TTS-12Hz-1.7B-Base`](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-Base)

- **Editeur** : Alibaba Qwen — **sortie** : 2026-01-21
- **Type** : synthese vocale — **parametres** : 1,9 B (aussi 0,6 B)
- **Licence** : Apache-2.0
- **Telechargements (30 j)** : 4 402 472 — **likes** : 641
- **Parametres (safetensors)** : 1 928 677 440
- **Notes** : Dix langues, clonage de voix depuis 3 secondes, premiere sortie audio mesuree autour de 100 ms sur GPU. Trois tete de gamme selon l'usage : Base, CustomVoice, VoiceDesign.
- **Formats derives / quants** :
  - [`Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice`](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice) — 1 287 073 telechargements
  - [`Qwen/Qwen3-TTS-12Hz-1.7B-VoiceDesign`](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-VoiceDesign) — 822 690 telechargements
  - [`Qwen/Qwen3-TTS-12Hz-0.6B-Base`](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-0.6B-Base) — 1 037 093 telechargements
  - [`Serveurperso/Qwen3-TTS-GGUF`](https://huggingface.co/Serveurperso/Qwen3-TTS-GGUF) — 1 793 479 telechargements

#### Kokoro 82M — [`hexgrad/Kokoro-82M`](https://huggingface.co/hexgrad/Kokoro-82M)

- **Editeur** : hexgrad — **sortie** : 2024-12-26
- **Type** : synthese vocale CPU — **parametres** : 82 M
- **Licence** : Apache-2.0
- **Telechargements (30 j)** : 14 090 918 — **likes** : 7 510
- **Notes** : Le modele TTS open-weights le plus telecharge au monde (14 M de telechargements), 9 langues, tourne sur CPU. Il synthetise la phrase entiere avant de jouer, soit environ une seconde de latence.

#### Chatterbox — [`ResembleAI/chatterbox`](https://huggingface.co/ResembleAI/chatterbox)

- **Editeur** : Resemble AI — **sortie** : 2025-04-24
- **Type** : synthese vocale — **parametres** : 110 M a 0,5 B
- **Licence** : MIT
- **Telechargements (30 j)** : 4 110 994 — **likes** : 1 966
- **Notes** : Clonage de voix depuis 5 a 10 s, version Flash a 118 ms avant le premier son, plus de 20 langues en Multilingual V3. Sous MIT.

#### Ming-3.0-tts — [`inclusionAI/Ming-3.0-tts-0.5B`](https://huggingface.co/inclusionAI/Ming-3.0-tts-0.5B)

- **Editeur** : InclusionAI (Ant Group) — **sortie** : 2026-09-22
- **Type** : synthese vocale — **parametres** : 0,5 B dense + 7,9 B-A1,3 B MoE
- **Licence** : MIT
- **Telechargements (30 j)** : 18 382 — **likes** : 259
- **Parametres (safetensors)** : 1 479 454 868
- **Notes** : Meilleur score d'un modele open-weights livrable par une entreprise (Elo 1188 sur Artificial Analysis), 1er en robustesse de prononciation, sous MIT. Controle du jeu par langage naturel et balises paralinguistiques.
- **Formats derives / quants** :
  - [`inclusionAI/Ming-3.0-tts-tiny`](https://huggingface.co/inclusionAI/Ming-3.0-tts-tiny) — 4 223 telechargements
  - [`audio-cpp/Ming-3.0-TTS-0.5B-GGUF`](https://huggingface.co/audio-cpp/Ming-3.0-TTS-0.5B-GGUF) — 90 151 telechargements
  - [`Comfy-Org/Ming-3.0-TTS`](https://huggingface.co/Comfy-Org/Ming-3.0-TTS) — 2 229 telechargements

#### Drama 3 — [`fishaudio/drama-3`](https://huggingface.co/fishaudio/drama-3)

- **Editeur** : Fish Audio — **sortie** : 2026-10-01
- **Type** : synthese vocale — **parametres** : 35,9 B
- **Licence** : Fish Audio (non commercial)
- **Telechargements (30 j)** : 141 775 — **likes** : 1 383
- **Parametres (safetensors)** : 35 899 643 008
- **Notes** : Meilleur Elo des modeles a poids ouverts sur le classement TTS d'Artificial Analysis (1245), mais la licence interdit l'usage commercial.
- **Formats derives / quants** :
  - [`ggml-org/drama-3-GGUF`](https://huggingface.co/ggml-org/drama-3-GGUF) — 85 055 telechargements
  - [`Jmica/Drama-3-GGUF`](https://huggingface.co/Jmica/Drama-3-GGUF) — 704 354 telechargements

#### Phonon 31M — [`gradium/phonon-31m-en`](https://huggingface.co/gradium/phonon-31m-en)

- **Editeur** : Gradium — **sortie** : 2026-10-19
- **Type** : synthese vocale temps reel CPU — **parametres** : 41 M
- **Licence** : Apache-2.0
- **Telechargements (30 j)** : 450 647 — **likes** : 210
- **Parametres (safetensors)** : 41 096 035
- **Notes** : 30 a 100 ms avant le premier son sur un seul coeur CPU de MacBook : la latence la plus basse mesuree. Le modele 31M anglais est sous Apache-2.0 ; les modeles 40M multilingues sont en CC BY-NC 4.0.
- **Formats derives / quants** :
  - [`gradium/phonon-40m-multilingual`](https://huggingface.co/gradium/phonon-40m-multilingual) — 25 552 telechargements

#### Pocket TTS — [`kyutai/pocket-tts`](https://huggingface.co/kyutai/pocket-tts)

- **Editeur** : Kyutai — **sortie** : 2025-12-29
- **Type** : synthese vocale CPU — **parametres** : 100 M (aussi 1,9 M a 18,2 M)
- **Licence** : CC BY 4.0
- **Telechargements (30 j)** : 1 372 — **likes** : 2 392
- **Acces** : depot soumis a autorisation (`auto`)
- **Notes** : 7 langues, clonage depuis un court enregistrement, 250 a 430 ms sur CPU. Base de la famille Phonon.

#### MOSS-TTS v1.5 — [`OpenMOSS-Team/MOSS-TTS-v1.5`](https://huggingface.co/OpenMOSS-Team/MOSS-TTS-v1.5)

- **Editeur** : OpenMOSS — **sortie** : 2026-05-25
- **Type** : synthese vocale — **parametres** : 8,5 B
- **Licence** : Apache-2.0
- **Telechargements (30 j)** : 63 086 — **likes** : 221
- **Parametres (safetensors)** : 8 489 841 664
- **Notes** : 20 langues, clonage depuis 3 a 10 s, environ 180 ms avant le premier son sur un GPU L20. Sous Apache-2.0.
- **Formats derives / quants** :
  - [`OpenMOSS-Team/MOSS-TTS-Local-Transformer-v1.5`](https://huggingface.co/OpenMOSS-Team/MOSS-TTS-Local-Transformer-v1.5) — 57 423 telechargements

#### Magpie TTS Multilingual — [`nvidia/magpie_tts_multilingual_357m`](https://huggingface.co/nvidia/magpie_tts_multilingual_357m)

- **Editeur** : NVIDIA — **sortie** : 2025-12-11
- **Type** : synthese vocale — **parametres** : 357 M
- **Licence** : NVIDIA Open Model
- **Telechargements (30 j)** : 16 646 — **likes** : 252
- **Notes** : 12 langues, cinq voix préréglées, integration NeMo et Riva. Pas de clonage de voix.

#### CosyVoice 3 — [`FunAudioLLM/Fun-CosyVoice3-0.5B-2512`](https://huggingface.co/FunAudioLLM/Fun-CosyVoice3-0.5B-2512)

- **Editeur** : Alibaba FunAudioLLM — **sortie** : 2025-12-11
- **Type** : synthese vocale — **parametres** : 0,5 B
- **Licence** : Apache-2.0
- **Telechargements (30 j)** : 130 296 — **likes** : 702
- **Notes** : 9 langues plus 18 dialectes chinois, clonage inter-langues, environ 150 ms avant le premier son. Sous Apache-2.0.

#### OmniVoice — [`k2-fsa/OmniVoice`](https://huggingface.co/k2-fsa/OmniVoice)

- **Editeur** : k2-fsa (Next-gen Kaldi) — **sortie** : 2026-03-30
- **Type** : synthese vocale — **parametres** : 0,6 B
- **Licence** : voir la carte du modele
- **Telechargements (30 j)** : 3 763 753 — **likes** : 1 808
- **Parametres (safetensors)** : 612 577 288
- **Notes** : 3,8 M de telechargements en neuf mois, l'un des modeles vocaux les plus utilises de l'ecosysteme k2-fsa.

### Musique

#### ACE-Step 1.5 — [`ACE-Music/Ace-Step1.5`](https://huggingface.co/ACE-Music/Ace-Step1.5)

- **Editeur** : ACE Music — **sortie** : 2026-01-23
- **Type** : musique chantee — **parametres** : —
- **Licence** : MIT (usage commercial des sorties autorise)
- **Telechargements (30 j)** : 122 568 — **likes** : 1 022
- **Notes** : La licence la plus propre du champ musical : MIT sur le code et les poids, avec une autorisation commerciale explicite des morceaux generes. Outillage d'edition le plus riche (cover, repaint, extraction de stems, multi-piste).
- **Formats derives / quants** :
  - [`Serveurperso/ACE-Step-1.5-GGUF`](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF) — 910 386 telechargements
  - [`ACE-Music/acestep-5Hz-lm-0.6B`](https://huggingface.co/ACE-Music/acestep-5Hz-lm-0.6B) — 21 576 telechargements

#### ACE-Music V1 Flash — [`ACE-Music/ACE-Music-V1-Flash`](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash)

- **Editeur** : ACE Music — **sortie** : 2026-12-11
- **Type** : musique chantee — **parametres** : —
- **Licence** : ACE (custom)
- **Telechargements (30 j)** : 5 367 — **likes** : 671
- **Notes** : Tout dernier cru musical de l'index (11 decembre 2026), variante rapide de la famille ACE-Step. Tres bon accueil en quelques jours.
- **Formats derives / quants** :
  - [`Comfy-Org/ACE-Music-V1-Flash`](https://huggingface.co/Comfy-Org/ACE-Music-V1-Flash) — 36 946 telechargements
  - [`audio-cpp/ACE-Music-V1-Flash-GGUF`](https://huggingface.co/audio-cpp/ACE-Music-V1-Flash-GGUF) — 21 136 telechargements

#### YuE2 3B — [`m-a-p/YuE2-3B`](https://huggingface.co/m-a-p/YuE2-3B)

- **Editeur** : Multimodal Art Projection (m-a-p) — **sortie** : 2026-09-09
- **Type** : musique chantee — **parametres** : 3,6 B
- **Licence** : CC BY-NC 4.0 (poids)
- **Telechargements (30 j)** : 17 951 — **likes** : 1 243
- **Parametres (safetensors)** : 3 630 684 224
- **Notes** : Score musical editable avant rendu, reprises zero-shot, mode instrumental. Les particuliers peuvent monétiser les sorties gratuitement ; les entreprises doivent payer une licence.
- **Formats derives / quants** :
  - [`Serveurperso/YuE2-GGUF`](https://huggingface.co/Serveurperso/YuE2-GGUF) — 1 115 330 telechargements
  - [`audio-cpp/Yue2-3B-GGUF`](https://huggingface.co/audio-cpp/Yue2-3B-GGUF) — 239 628 telechargements
  - [`m-a-p/YuE2-Vae`](https://huggingface.co/m-a-p/YuE2-Vae) — 17 479 telechargements

#### HeartMuLa oss 3B — [`HeartMuLa/HeartMuLa-oss-3B`](https://huggingface.co/HeartMuLa/HeartMuLa-oss-3B)

- **Editeur** : HeartMuLa — **sortie** : 2026-01-14
- **Type** : musique chantee — **parametres** : 3,9 B
- **Licence** : Apache-2.0
- **Telechargements (30 j)** : 1 361 — **likes** : 263
- **Parametres (safetensors)** : 3 938 113 536
- **Notes** : Paroles et balises de structure dans le texte d'entree, Apache-2.0. Reputation solide sur le controle des paroles ; l'ecoute independante trouve son style plus uniforme.
- **Formats derives / quants** :
  - [`HeartMuLa/HeartMuLaGen`](https://huggingface.co/HeartMuLa/HeartMuLaGen) — 3 668 telechargements
  - [`HeartMuLa/HeartCodec-oss-20260123`](https://huggingface.co/HeartMuLa/HeartCodec-oss-20260123) — 5 762 telechargements

#### MiniMax Music 3 — [`MiniMaxAI/MiniMax-Music3`](https://huggingface.co/MiniMaxAI/MiniMax-Music3)

- **Editeur** : MiniMax — **sortie** : 2026-08-07
- **Type** : musique — **parametres** : 2,4 B
- **Licence** : voir la carte du modele
- **Telechargements (30 j)** : 5 876 — **likes** : 1 566
- **Parametres (safetensors)** : 2 431 905 920
- **Notes** : Modele musical de MiniMax, l'un des plus aimes du champ audio sur Hugging Face.

#### Magenta RealTime 3 — [`google/magenta-realtime-3`](https://huggingface.co/google/magenta-realtime-3)

- **Editeur** : Google — **sortie** : 2026-12-07
- **Type** : musique live, audio vers audio — **parametres** : —
- **Licence** : CC BY 4.0
- **Telechargements (30 j)** : 17 995 — **likes** : 480
- **Notes** : Generation musicale en temps reel et continue a partir d'audio et de texte : le modele pour improviser avec la machine plutot que pour produire un morceau fini. Sortie toute recente.
- **Formats derives / quants** :
  - [`audio-cpp/Magenta-RealTime-3-GGUF`](https://huggingface.co/audio-cpp/Magenta-RealTime-3-GGUF) — 12 494 telechargements

### Audio general et effets sonores

#### Stable Audio 3 Medium — [`stabilityai/stable-audio-3-medium`](https://huggingface.co/stabilityai/stable-audio-3-medium)

- **Editeur** : Stability AI — **sortie** : 2026-05-17
- **Type** : audio instrumental, sound design — **parametres** : 2,3 B
- **Licence** : Stability Community (< 1 M$ de CA)
- **Telechargements (30 j)** : 107 864 — **likes** : 771
- **Parametres (safetensors)** : 2 305 495 793
- **Acces** : depot soumis a autorisation (`auto`)
- **Notes** : Le modele instrumental de reference : jusqu'a 6 min 20 en 44,1 kHz stereo, inpainting et continuation. Pas de voix chantee. Licence commerciale sous 1 M$ de chiffre d'affaires.

#### Stable Audio 3 Small Music — [`stabilityai/stable-audio-3-small-music`](https://huggingface.co/stabilityai/stable-audio-3-small-music)

- **Editeur** : Stability AI — **sortie** : 2026-05-17
- **Type** : audio instrumental — **parametres** : 0,57 B
- **Licence** : Stability Community (< 1 M$ de CA)
- **Telechargements (30 j)** : 23 792 — **likes** : 302
- **Parametres (safetensors)** : 567 573 761
- **Acces** : depot soumis a autorisation (`auto`)
- **Notes** : Version legere (567 M) pour l'instrumental, capable de tourner sur CPU : 120 s generes en environ 6 s sur un CPU de Mac.
- **Formats derives / quants** :
  - [`Comfy-Org/stable-audio-3`](https://huggingface.co/Comfy-Org/stable-audio-3) — 345 730 telechargements

#### Stable Audio 3 Small SFX — [`stabilityai/stable-audio-3-small-sfx`](https://huggingface.co/stabilityai/stable-audio-3-small-sfx)

- **Editeur** : Stability AI — **sortie** : 2026-05-17
- **Type** : effets sonores — **parametres** : 0,57 B
- **Licence** : Stability Community (< 1 M$ de CA)
- **Telechargements (30 j)** : 69 857 — **likes** : 603
- **Parametres (safetensors)** : 567 573 761
- **Acces** : depot soumis a autorisation (`auto`)
- **Notes** : Specialise effets sonores et ambiances, meme base legere que la version musique.

---

## Variantes communautaires notables

Contrairement aux modeles de langage, l'ecosysteme image et video n'a pas de mouvement
« abliterated » structure : les variantes non censurees y prennent la forme de **LoRA** ou de
**re-quantifications d'un modele de base deja debride**. Les plus telechargees sont listees ici, sans
recommandation d'usage.

| Variante | Base | Format | DL 30 j | Likes |
|----------|------|--------|---------|-------|
| [`chatrlabs/Qwen-Image-2.1-Uncensored-Omni-Quantized`](https://huggingface.co/chatrlabs/Qwen-Image-2.1-Uncensored-Omni-Quantized) | Qwen-Image 2.1 | uncensored quantifie | 1 423 375 | 1 684 |
| [`ChrisColeTech/LTX-2.5-uncensored-v1.1-FP8`](https://huggingface.co/ChrisColeTech/LTX-2.5-uncensored-v1.1-FP8) | LTX-2.5 | uncensored FP8 | 188 768 | 339 |
| [`lopi999/Wan2.2-I2V_General-NSFW-LoRA`](https://huggingface.co/lopi999/Wan2.2-I2V_General-NSFW-LoRA) | Wan 2.2 | LoRA NSFW | 539 137 | 278 |

## Telecharger

```bash
# poids officiels d'un modele
hf download Lightricks/LTX-2.5 --local-dir ./models/LTX-2.5

# un quant GGUF precis
hf download unsloth/Qwen-Image-2.1-GGUF --include "*Q4_K_M*" --local-dir ./models/qwen-image-gguf

# via le script du depot (resolution automatique du nom)
./scripts/download.sh ltx-25
./scripts/download.sh qwen-image-21 unsloth/Qwen-Image-2.1-Turbo-GGUF
```

## Mise a jour de l'index

```bash
python3 scripts/check_updates.py          # rafraichit data/models.json depuis l'API HF
python3 scripts/check_updates.py --check  # signale uniquement les depots indisponibles
```

## Licence de ce depot

Le contenu de cet index (README, metadonnees, scripts) est publie sous **MIT**. Chaque modele reste
soumis a sa propre licence : verifiez-la avant tout usage commercial. Plusieurs modeles majeurs de cet
index sont **non commerciaux** (FLUX.2 [dev], Drama 3, YuE2) ou **restreints geographiquement**
(MiniMax H3, HunyuanVideo 1.5), et les sorties generees peuvent avoir un statut different de celui des
poids.
