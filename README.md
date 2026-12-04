# Mynd catalog

Catalogue officiel des extensions de [Mynd](https://github.com/rokals/mynd).
Ce dépôt ne contient **que des fiches et des liens** : les fichiers lourds (modèles, LoRA) restent
hébergés sur Hugging Face et sont téléchargés par Mynd à la demande.

## Règle de licence

N'entrent ici que des ressources qui autorisent l'usage commercial sans restriction particulière :
`MIT`, `Apache-2.0`, `CC0-1.0`, `CC-BY-4.0`, `openrail++` et `creativeml-openrail-m` (licences OpenRAIL : usage
commercial autorisé, avec les restrictions d'usage de la licence).

Les réuploads de modèles d'autres auteurs (ex. copies de Civitai) sont exclus : leur licence affichée n'est pas fiable.

## Format (`catalog.json`, schéma 1)

| Champ | Obligatoire | Rôle |
|---|---|---|
| `id` | oui | Identifiant unique |
| `name` | oui | Nom affiché |
| `category` | oui | `model`, `lora` ou `tool` |
| `version` | oui | Version de la fiche |
| `license` | oui | Licence de la ressource |
| `description` | non | Texte par langue (`en`, `fr`) |
| `size_mb` | non | Taille approximative du téléchargement |
| `sources` | oui | Liste de `{ hf_repo, revision?, allow_patterns?, target? }` |
| `worker` | modèle / outil | Worker Python qui pilote l'extension |
| `base_model` | LoRA | `id` du modèle compatible |
| `lora_kind` | LoRA | `style`, `view`, `subject` ou `other` |
| `trigger` | LoRA | Mot-déclencheur à ajouter au prompt |
| `default_weight` | LoRA | Force conseillée |
| `min_weight` / `max_weight` | LoRA | Bornes du curseur (défaut 0 à 2 ; les « sliders » vont de -3 à 3) |
