# Journal de bord — Semaine 4 (23 au 28 novembre 2026)

> « Ce qui n'est pas écrit n'a pas été fait. »

Dans le cadre de ma formation pour devenir ingénieur DevOps, nous avons un projet fil rouge
qui nous permet de maîtriser de manière pratique les concepts étudiés.
Ce fichier documente les commandes de la **semaine 4**.
>Mboa Market en conteneurs

## Récapitulatif

| Ticket | Sujet | Statut |
|---|---|---|
| OPS-901 |★ ① Tes réglages Git d'équipe | ✅ |
| OPS-902 |★ ② Une branche par sujet : la promo de Noël  | ✅ |
| OPS-903 |★★ Rebase sur le main de l'équipe, avec un conflit | ✅ |
| OPS-904 |★★ Trois brouillons, un seul commit |✅ |
| OPS-905 |★★La fusion, et la version v1.1.0 | ✅ |
| OPS-906 |★★  Annuler sans réécrire l'histoire |✅ |

---

## OPS-901 ★ ① Tes réglages Git d'équipe

```bash
git config --global user.name "Ton Prénom Ton Nom"
git config --global user.email "12345678+compte@users.noreply.github.com"
git config --global pull.rebase true            # git pull rebase au lieu de fusionner
git config --global core.editor nano            # l'éditeur du rebase -i
git config --global alias.lg "log --oneline --graph --all"
```
---

## OPS-902 Une branche par sujet : la promo de Noël
**Terminé quand** `feature/promo-noel` a un commit `feat: …` (des messages Conventional Commits)
qui ajoute la ligne, et qu'elle est sur le dépôt d'équipe.

```bash
git switch main
git swhitch -c feature/promo-noel
echo "Panettone de Noël;3500" >> catalogue.csv
git add catalogue.csv
git commit -m "feat: panettone de Noël au catalogue"
git push -u origin feature/promo-noel
git lg
```
```text
* 3ebd88c (HEAD -> feature/promo-noel, origin/feature/promo-noel) feat: panettone de Noël au catalogue

```
---

## OPS-903 ★★ Rebase sur le main de l'équipe, avec un conflit

Ta branche part d'un vieux `main`. Rattrape celui de l'équipe, en rebase.
**Terminé quand** `feature/promo-noel` contient le travail d'Awa, sans commit de fusion, que
`catalogue.csv` garde les deux lignes sans marqueur de conflit, et que la branche rebasée est
poussée.

### On fait télécharge ce qui est sur origin avec fetch sans fusionner

```bash
git fetch
git lg
```

```text
* 3ebd88c (HEAD -> feature/promo-noel, origin/feature/promo-noel) feat: panettone de Noël au catalogue
| * fe4b59e (feature/livraison) corrige une faute
| * db67372 wip 2
| * df74e86 wip
|/  
| * 65dd479 (origin/main, origin/HEAD) fix: prix du riz à 45 000 FCFA
| * 1cd4158 feat: le café de l'Ouest au catalogue
|/  
* cc3811a (main) docs: comment travailler sur le catalogue
* 4a9223b feat: le catalogue de la boutique

```
### on envoie notre trvail sur le main

```bash
git rebase origin/main
```

```text
Auto-merging catalogue.csv
CONFLICT (content): Merge conflict in catalogue.csv
error: could not apply 3ebd88c... feat: panettone de Noël au catalogue
hint: Resolve all conflicts manually, mark them as resolved with
hint: "git add/rm <conflicted_files>", then run "git rebase --continue".
hint: You can instead skip this commit: run "git rebase --skip".
hint: To abort and get back to the state before "git rebase", run "git rebase --abort".
Could not apply 3ebd88c... feat: panettone de Noël au catalogue

```
>[!NOTE]
> on a un conflit dans le fichier catalogue.csv
### On résoud le conflit en gardant les deux lignes café et le panettone et on enlève les marquers
```bash
nano catalogue.csv
```
```text
 produit;prix
 2 Savon de Marseille;450
 3 Riz parfumé 5 kg;45000
 4 Huile de palme 1 L;1600
 5 Poivre de Penja 100 g;1500
 6
 7 Café de l'Ouest 250 g;2000
 8
 9 Panettone de Noël;3500
10



```
### On ajoute le fichier au staged et on continue le rebase avant de faire un push prudement

```bash
git add catalogue.csv
git rebase --continue
git push --force-with-lease     # ta branche a été réécrite : on la repousse, prudemment
```
```text
[detached HEAD 25ea869] feat: panettone de Noël au catalogue
 1 file changed, 3 insertions(+)
Successfully rebased and updated refs/heads/feature/promo-noel.

```
---
## OPS-904 ★★ Trois brouillons, un seul commit
`feature/livraison` a trois commits : `wip`, `wip 2`, `corrige une faute`. Avant une PR, on range.
**Terminé quand** `feature/livraison` n'a plus qu'un commit à elle, avec un message `feat: …`, et le
même `livraison.txt` qu'avant (le rangement ne change pas le résultat).
```bash
 git switch feature/livraison
 git lg
```
```text
* 25ea869 (origin/feature/promo-noel, feature/promo-noel) feat: panettone de Noël au catalogue
* 65dd479 (origin/main, origin/HEAD) fix: prix du riz à 45 000 FCFA
* 1cd4158 feat: le café de l'Ouest au catalogue
| * fe4b59e (HEAD -> feature/livraison) corrige une faute
| * db67372 wip 2
| * df74e86 wip
|/  
* cc3811a (main) docs: comment travailler sur le catalogue
* 4a9223b feat: le catalogue de la boutique

 ```
### On fait un rebase pour néttoyer les commmits

```bash
git rebase -i main
```
```text
pick fe4b59e corrige une faute
fixup db67372 wip 2
fixup  df74e86 wip

```
>[!NOTE]
> On fait un `fixup` sur les deux derniers et on laisse le premier a pick. ceci va fusionner tous les commits au premier tout on conservant uniquement le message du premier commit `wip`

```text
* 3a1c32b (HEAD -> feature/livraison) wip
| * 25ea869 (origin/feature/promo-noel, feature/promo-noel) feat: panettone de Noël au catalogue
| * 65dd479 (origin/main, origin/HEAD) fix: prix du riz à 45 000 FCFA
| * 1cd4158 feat: le café de l'Ouest au catalogue
|/  
* cc3811a (main) docs: comment travailler sur le catalogue
* 4a9223b feat: le catalogue de la boutique

```
>[!NOTE]
>on a maintenant un seul commit `3a1c32b` avec un seul message. maintenant on peut modifier le message du commit pour plus de clarté

### On ammende le commit
```bash
git commit --amend -m "feat: livraison gratuite dès 20 000 FCFA"
git lg                          # un seul commit sur la branche
```

```text
* 82a4806 (HEAD -> feature/livraison) feat: livraison gratuite dès 20 000 FCFA
| * 25ea869 (origin/feature/promo-noel, feature/promo-noel) feat: panettone de Noël au catalogue
| * 65dd479 (origin/main, origin/HEAD) fix: prix du riz à 45 000 FCFA
| * 1cd4158 feat: le café de l'Ouest au catalogue
|/  
* cc3811a (main) docs: comment travailler sur le catalogue
* 4a9223b feat: le catalogue de la boutique
```
---
## OPS-905 ★★ La fusion, et la version v1.1.0
Ta promo est relue et acceptée : on la fusionne dans `main`, comme le bouton « Rebase and merge » de
GitHub, puis on pose une version.
**Terminé quand** `main`, sur le dépôt d'équipe, contient la promo, sans commit de fusion, et que la
version `v1.1.0` est un **tag annoté** sur un commit de `main` qui contient la promo.

```bash
git switch main
git pull                                    # main rattrape origin/main (pull.rebase)
git merge --ff-only feature/promo-noel      # avance rapide : pas de commit de fusion
git push
git tag -a v1.1.0 -m "Mboa Market 1.1.0 : le panettone de Noël"
git push origin v1.1.0                      # les tags ne partent pas avec git push
```
---

## OPS-906 ★★ Annuler sans réécrire l'histoire

Awa a poussé « fix: prix du riz à 45 000 FCFA » : une erreur (4 500, pas 45 000). Le commit est déjà
sur `main`, partagé : on ne le supprime pas, on l'**annule**.
### on identifiant du mauvais commit

```bash
git switch main && git pull
git log --oneline -5                       # repère l'identifiant du mauvais commit
```
```text
25ea869 (HEAD -> main, tag: v1.1.0, origin/main, origin/feature/promo-noel, origin/HEAD, feature/promo-noel) feat: panettone de Noël au catalogue
65dd479 fix: prix du riz à 45 000 FCFA
1cd4158 feat: le café de l'Ouest au catalogue
cc3811a docs: comment travailler sur le catalogue
4a9223b feat: le catalogue de la boutique

```
>[!NOTE]
> le commit est le `65dd479`

### on change le message du commit

```bash
git revert 65dd479 
```
```text
	Revert "fix: prix du riz à 4500 FCFA"
 	This reverts commit 65dd479b5173ac0460b6b34bf63f0bdb75eb655b.
```
```text
	Auto-merging catalogue.csv
	[main 1b99f56] Revert "fix: prix du riz à 4500 FCFA"
	 1 file changed, 1 insertion(+), 1 deletion(-)

```
---
## OPS-907 ★★ Retrouver un travail perdu
Une branche `fix/tva` avait un commit « fix: TVA à 19,25 % ». Elle a été supprimée. Le commit, lui,
est encore là : le reflog note chaque déplacement de `HEAD`.
**Terminé quand** la branche `fix/tva` est revenue, sur son commit « fix: TVA à 19,25 % ».

### on cherhcer le commit 

```bash
git reflog | grep -i tva  
```
```text
cc3811a HEAD@{17}: checkout: moving from fix/tva to main
f5d5cf4 HEAD@{18}: commit: fix: TVA à 19,25 %
cc3811a HEAD@{19}: checkout: moving from main to fix/tva

```
> le commit `f5d5cf4`
### on le fait revinir dans une banch 

```bash
git branch fix/tva <identifiant>
git lg
```

```text
* 1b99f56 (HEAD -> main, origin/main, origin/HEAD) Revert "fix: prix du riz à 4500 FCFA"
* 25ea869 (tag: v1.1.0, origin/feature/promo-noel, feature/promo-noel) feat: panettone de Noël au catalogue
* 65dd479 fix: prix du riz à 45 000 FCFA
* 1cd4158 feat: le café de l'Ouest au catalogue
| * 82a4806 (feature/livraison) feat: livraison gratuite dès 20 000 FCFA
|/  
| * f5d5cf4 (fix/tva) fix: TVA à 19,25 %
|/  
* cc3811a docs: comment travailler sur le catalogue
* 4a9223b feat: le catalogue de la boutique

```
