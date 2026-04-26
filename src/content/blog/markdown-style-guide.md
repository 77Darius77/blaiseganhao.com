---
title: 'Guide de syntaxe Markdown'
description: 'Référence complète de la syntaxe Markdown pour rédiger des articles sur ce site.'
pubDate: 'Jun 19 2024'
heroImage: '../../assets/blog-placeholder-1.jpg'
category: 'Sciences'
subcategory: 'Mathématiques'
tags: ['rédaction', 'format', 'technologie', 'méthode']
---

Voici un exemple de syntaxe Markdown de base utilisable dans les articles de ce site.

## Titres

Les titres s'écrivent avec le caractère `#` suivi d'un espace :

```
# H1
## H2
### H3
#### H4
##### H5
###### H6
```

## Paragraphes

Les paragraphes sont séparés par une ligne vide. Utilisez deux espaces en fin de ligne pour forcer un saut de ligne sans créer un nouveau paragraphe.

## Emphase

- *Italique* : `*texte*` ou `_texte_`
- **Gras** : `**texte**` ou `__texte__`
- ***Gras italique*** : `***texte***`

## Listes

**Non ordonnées :**

```
- Premier élément
- Deuxième élément
  - Sous-élément
```

**Ordonnées :**

```
1. Premier
2. Deuxième
3. Troisième
```

## Liens et images

```
[texte du lien](https://example.com)
![texte alternatif](chemin/vers/image.jpg)
```

## Citations

> "Toute grande vérité commence comme une hérésie."
> — George Bernard Shaw

## Code

Inline : `const x = 42;`

Bloc :

```javascript
function bonjour(nom) {
    return `Bonjour, ${nom} !`;
}
```

## Tableau

| Colonne A | Colonne B | Colonne C |
| --------- | --------- | --------- |
| Cellule   | Cellule   | Cellule   |
| Cellule   | Cellule   | Cellule   |

## Séparateur

---

## Note de bas de page

Astro supporte les notes de bas de page via la syntaxe `[^1]`.
