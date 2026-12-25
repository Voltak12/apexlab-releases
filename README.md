# Ingénieur d'Apex Lab

Fichiers téléchargés par l'appli Apex Lab quand on installe l'ingénieur vocal, en morceaux vérifiés par empreinte.

- Modèle de compréhension : entraîné pour Apex Lab à partir de [Sentence-CamemBERT large](https://huggingface.co/dangvantuan/sentence-camembert-large) (licence Apache 2.0), modifié : têtes de classement ajoutées, format ONNX 8 bits.
- `4b884c203b0f.0` : ONNX Runtime Web, Microsoft (licence MIT).
- `6054e825397b.0` et `.1` : réglage de la grande IA pour parler comme un ingénieur de course (adaptateur LoRA, format GGUF), entraîné pour Apex Lab sur des phrases écrites pour l'appli, à partir de [Gemma 4 E2B](https://huggingface.co/google/gemma-4-E2B-it) (licence Apache 2.0). Le modèle Gemma lui-même n'est pas ici.
