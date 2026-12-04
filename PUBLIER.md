# Publier le site

Première mise en ligne : suis `COMMENCER-ICI.md`.
Ce fichier sert pour la suite : mises à jour et domaine personnalisé.

---

## Publier une mise à jour

1. Modifie la page dans `src/` (jamais les `.html` de la racine, qui sont régénérés)
2. Régénère :

```bash
python3 outils/build.py
```

3. GitHub Desktop : résumé → **Commit to main** → **Push origin**

Les chemins du site sont relatifs : la même version marche en double-clic, sur GitHub Pages et sur un vrai domaine.

---

## Le jour du vrai domaine

Exemple avec `queenklean.fr`.

**1. Changer l’adresse.** En haut de `outils/build.py` : `SITE_URL = "https://queenklean.fr/"`, puis `python3 outils/build.py`.
Le build met à jour les balises canonical et og, le sitemap, le robots.txt et la page 404, et crée le fichier `CNAME`. Commit + Push.

**2. Pointer le DNS** chez le registrar du domaine :

| Type | Nom | Valeur |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | cleis69.github.io |

**3. Sur GitHub, Settings → Pages** : renseigne le domaine, puis coche *Enforce HTTPS* une fois le certificat émis.

---

## Avant de communiquer sur le site

Voir la liste « À valider avant la mise en ligne » dans `SITE.md` : numéro, déclaration services à la personne, promesses de service, mentions légales, vraies photos.
