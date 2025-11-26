L’objectif principal est de nettoyer automatiquement la fin d’un texte en supprimant les signatures, les séparateurs, les footers d’emails et tous les motifs indésirables qui apparaissent généralement en bas d’un document.

Ma fonction procède en plusieurs étapes successives : d’abord un passage ligne par ligne pour détecter les motifs clairs de footer, ensuite une analyse du dernier bloc de texte, et enfin une vérification finale pour supprimer les séparateurs restants.

---

## 1. Parcours ligne par ligne pour repérer les footers

La fonction commence par découper le texte en lignes :

```python
lines = body.splitlines()
cleaned = []
```

Ensuite, j’utilise trois expressions régulières pour identifier les motifs typiques des footers.

---

### a) Détection des longues lignes de tirets, égal ou symboles (CAS 1)

Je détecte les lignes qui contiennent **au moins 20 fois le même symbole**, généralement des séparateurs de footer :

```python
simple_footer_pattern = re.compile(r"^\s*([-=_#]{20,})\s*$")
```

Quand ce motif apparaît, je sais que le footer commence ici, donc je coupe immédiatement le texte.

---

### b) Gestion du cas particulier : la ligne "`--`" seule (CAS 1 bis)

Si une ligne contient uniquement "`--`", j’active un mode qui ignore **toutes les lignes suivantes**, car dans beaucoup d’emails, "`--`" marque le début de la signature :

```python
if stripped == "--":
    skip_footer = 'all'
```

---

### c) Motifs de type “--” précédés de caractères (CAS 3)

Pour les variations comme :

* `>--`
* `| --`
* `: --`
* `> | --`

j’utilise une expression régulière plus riche :

```python
dash_patterns = re.compile(r"^\s*([>:|]?\s*>?\s*\|?\s*--+)\s*$")
```

Dans ce cas, je supprime toutes les lignes **jusqu’à la prochaine ligne vide** (footer multi-ligne classique).

---

### d) Application du mode `skip_footer`

Selon le motif trouvé :

* `skip_footer = 'all'` → j’ignore toutes les lignes suivantes.
* `skip_footer = 'until_empty'` → j’ignore jusqu’à une ligne vide ou une ligne contenant `--`.

Tant que le skip est actif, les lignes sont ignorées.

---

## 2. Analyse du dernier bloc de texte (≤ 5 lignes)

Une fois les premières suppressions faites, j’analyse le dernier petit bloc du texte, que je limite à 5 lignes pour éviter de trop retirer.

Ce bloc peut contenir :

* une signature,
* une adresse email,
* un numéro de téléphone,
* une ligne formée de tirets.

Je commence par reconstruire ce bloc :

```python
while block_start >= 0 and len(block) < 5 ...
```

---

### a) Si une ligne contient uniquement des tirets `"--"`

Dans ce cas, je coupe tout ce qui se trouve **à partir de cette ligne**, car c’est clairement un marqueur :

```python
if re.fullmatch(r"\s*--+\s*", l)
```

Je garde tout ce qui précède.

---

### b) Suppression des signatures (emails, domaines, institutions)

J’utilise une expression régulière qui reconnaît :

* adresses email (`something@domain.com`)
* domaines (`.com`, `.edu`, `.org`)
* institutions universitaires (University, Institute…)
* numéros de téléphone

```python
signature_pattern = re.compile(...)
```

Si ce motif apparaît dans le bloc final, je considère qu’il s’agit d’une signature et je coupe le texte juste avant.

---

### c) Sinon, je garde le bloc tel quel

Si aucun motif de footer n’est détecté dans ce bloc final, je n'y touche plus.

---

## 3. Suppression des lignes « droites » (≥ 20 caractères identiques)

En dernière étape, je recherche encore un type de séparateur commun :
une ligne composée de **20 fois le même caractère**, comme :

```
-------------------------
=========================
#########################
```

Si j’en trouve une, je coupe à cet endroit.
