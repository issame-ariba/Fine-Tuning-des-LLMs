# TP : Fine-tuning LoRA de Qwen2.5-1.5B-Instruct

Classification d'une tâche en texte libre vers un objet JSON : `categorie`, `priorite`, `bloquant`.

| Fichier | Rôle |
|---|---|
| `TP_LoRA.ipynb` | évaluation de base, entraînement LoRA, réévaluation, fusion |
| `train.jsonl` | données d'entraînement |
| `validation.jsonl` | évaluation avant et après le fine-tuning |
| `requirements.txt` | bibliothèques nécessaires |

## Exécution

```
pip install -r requirements.txt
```

Puis exécuter `TP_LoRA.ipynb` depuis ce dossier (GPU conseillé).

## Modèle fusionné

https://huggingface.co/issame12/qwen2.5-1.5b-lora-fusionne

Reconstituer le modèle (Git Bash) :

    cat modele_fusionne/model.safetensors.part-* > modele_fusionne/model.safetensors
