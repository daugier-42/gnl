# gnl — get_next_line

> Lecture ligne par ligne sur un file descriptor — Projet 42

## Description

Deux implémentations de `get_next_line` :

- **Liste_chainee** — lecture bufferisée avec liste chaînée de lignes
- **Max_Fd** — variante gérant plusieurs descripteurs de fichiers simultanément

La fonction retourne une ligne à chaque appel (sans le `\n`) jusqu'à la fin du fichier.

## Compilation

Chaque sous-dossier contient son propre `Makefile` :

```bash
cd Liste_chainee   # ou Max_Fd
make
```

## Compétences

`C` · `File descriptors` · `Buffers` · `Listes chaînées`

---

*Projet à des fins pédagogiques — École 42*
