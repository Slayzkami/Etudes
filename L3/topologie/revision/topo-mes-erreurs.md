---
aliases:
  - "Mes erreurs topologie"
  - "pièges personnels topo"
  - "erreurs topo"
tags:
  - topologie
  - topo/revision
---

# 🚨 Mes erreurs à ne plus faire

Les erreurs que j'ai **réellement** faites (bilan du 5 novembre, séances du 6 au 8, interro 2025-26 refaite le 8 novembre). Chacune : version fausse, version juste, comment la contrôler. À compléter à chaque séance, à relire **juste avant l'examen**. · [[topo-plan-de-revision|↩ Plan de révision]] · [[topo-index-definitions|↩ Index]]

## Définitions

> [!WARNING] 1. Prendre un théorème pour la définition de « compact »
> ❌ « Une partie $K$ est compacte ssi elle est fermée bornée. »
> ✅ Définition : de tout recouvrement ouvert on extrait un sous-recouvrement fini ; en pratique : toute suite de $K$ a une sous-suite qui converge **vers un point de $K$**. « Fermé borné » est un **théorème**, vrai seulement en dimension finie.
> **Contrôle** : si je cite « fermé borné », je dois avoir écrit « dans $\mathbb R^n$ ».
> → [[topo-espace-compact]], [[topo-borel-lebesgue]]

> [!WARNING] 2. Confondre adhérence et complémentaire
> ❌ « $A=]0,1]\cup\{2\}$, donc $\bar A=]-\infty,0]\cup]1,+\infty[\setminus\{2\}$. »
> ✅ L'adhérence **contient** $A$ : $\bar A=A$ + les points « collés » à $A$ $=[0,1]\cup\{2\}$.
> **Contrôle** : vérifier $A\subset\bar A$ (un point de $A$, comme $\frac12$, doit être dans ma réponse).
> → [[topo-adherence]]

## Fermés, ouverts, adhérence

> [!WARNING] 3. « Réunion de fermés, donc fermé » avec une réunion infinie
> ❌ « $X=\bigcup_n\{\frac1n\}\cup\{0\}$ est une réunion de fermés donc fermé. » (interro 2025-26)
> ✅ Seule une réunion **finie** de fermés est fermée ($\{\frac1n\}$ n'est pas fermé). Pour $X$ : complémentaire $=$ réunion d'intervalles ouverts, ou par les suites.
> **Contrôle** : chaque fois que j'écris « réunion », je me demande « finie ? ».
> → [[topo-stabilite-fermes]]

> [!WARNING] 4. Oublier la deuxième inclusion de l'adhérence
> ❌ « $(0,0)=\lim u_n$, donc $\bar X=\{x\ge0,\ y=x^2\}$. » (interro 2025-26)
> ✅ Deux inclusions : (1) les points ajoutés sont limites de suites de $X$ ; (2) **le candidat est fermé et contient $X$**, donc contient $\bar X$.
> **Contrôle** : ma rédaction de $\bar A$ contient-elle les mots « fermé » et « contient $A$ » ?
> → [[topo-calculer-interieur-adherence-frontiere]]

> [!WARNING] 5. Justifier l'intérieur avec les points d'un autre exercice
> ❌ Pour $A_1=[1,2[\cup\{5\}$ : « $2=\lim(2+\frac1{n+1})$ et $3=\lim(3+\frac1n)$… » (recopié de $]0,1]\cup\{2\}$).
> ✅ Seuls les points **de $A_1$** hors du candidat sont à traiter : $1$ et $5$ ($1-\frac1n\notin A_1\to1$, $5+\frac1n\notin A_1\to5$).
> **Contrôle** : lister d'abord « $A\setminus\text{candidat}=\{\dots\}$ ».

> [!WARNING] 6. Se tromper de signe pour sortir de l'ensemble
> ❌ Demi-disque $\{x^2+y^2<1,\ y\ge0\}$ : « $(0,\frac1{n+1})\notin X$ ».
> ✅ $(0,\frac1{n+1})$ est **dans** $X$ dès que $n\ge1$ ; pour sortir il faut $y<0$ : $(0,-\frac1{n+1})$.
> **Contrôle** : vérifier explicitement chaque condition de l'ensemble sur le point choisi.

> [!WARNING] 7. Comparer la mauvaise quantité
> ❌ $X=\{y=x^2\}$, $v_n=(1,1-\frac1n)$ : « $\notin X$ car $(1-\frac1n)^2\neq1$ ». (interro 2025-26)
> ✅ On compare $y$ à $x^2$ : $1-\frac1n\neq1^2$.
> **Contrôle** : réécrire la condition de l'ensemble avec les coordonnées du point.

> [!WARNING] 8. Image réciproque avec une fonction mal définie
> ❌ « On pose $f:A_2\to\mathbb R$ continue ; $\{f>0\}$ est ouvert. »
> ✅ « $f:\mathbb R\to\mathbb R$, $f(x)=x$ est continue et $A_2=f^{-1}(]0,+\infty[)$. » La fonction est **explicite** et définie sur **tout l'espace**.

## Rédaction

> [!WARNING] 9. Notations de suite
> ❌ « Soit $x_n=\frac1n$… $\lim_{x\to+\infty}x_n=0$ ».
> ✅ « Pour $n\in\mathbb N^*$, $x_n=\frac1n$… $x_n\to0$ quand $n\to+\infty$. » Dire **pourquoi** $x_n\in A$ ($0<\frac1n\le1$).

> [!WARNING] 10. Mauvaise formulation de « pas fermé »
> ❌ « Une suite de $A$ ne tend pas vers un point de $A$. »
> ✅ « Une suite de $A$ **converge vers un point hors de** $A$. »

> [!WARNING] 11. Coquilles qui changent le résultat
> ❌ « $[1,2]\cup\{2\}$ est fermé… » au lieu de $[1,2]\cup\{5\}$.
> ✅ Relire chaque ensemble recopié.

> [!WARNING] 12. Laisser une question vide
> ❌ « ∅ » (bilan, interro 2025-26 ex. 2.2 et 4).
> ✅ Écrire au moins la définition et la première phrase de la méthode : ça rapporte des points partiels.

> [!WARNING] 15. Confondre un disque et un carré (diagnostic du 15 novembre)
> ❌ « $D=\{x^2+y^2<1\}$ est équivalent à $]-1,1[\times]-1,1[$, donc $\bar D=[-1,1]\times[-1,1]$. »
> ✅ Le disque est **strictement contenu** dans le carré : $(0{,}9;\,0{,}9)$ est dans le carré mais $0{,}81+0{,}81>1$. L'adhérence est le disque **fermé** $\{x^2+y^2\le1\}$.
> **Contrôle** : tester un point « dans le coin » avant d'écrire une égalité d'ensembles.

> [!WARNING] 16. « Fermé par définition » et « inclus dans $[-1,1]$ » pour une partie de $\mathbb R^2$ (diagnostic du 15 novembre)
> ❌ « $K=\{x^2+y^2\le1\}$ est inclus dans $[-1,1]$ donc borné et est fermé par définition, donc compact. »
> ✅ « $K\subset[-1,1]^2$ (car $|x|,|y|\le1$), donc borné. $K=\varphi^{-1}([0,1])$ avec $\varphi(x,y)=x^2+y^2$ continue : fermé. Fermé et borné **dans $\mathbb R^2$** : compact. »
> **Contrôle** : « fermé » se **justifie** toujours (image réciproque ou suites) ; une partie de $\mathbb R^2$ est dans un **carré** $[-1,1]^2$, pas dans un intervalle.

> [!WARNING] 17. Appliquer la recette « pas ouvert » à un ensemble ouvert (séance du 16 novembre)
> ❌ $A=]0,1[\cup]1,2[$ : « $y_n=\frac32+\frac1n\notin A$ car $\frac32<y_n<\frac52$ ». Or $y_4=\frac74\in A$.
> ✅ $A$ est une réunion d'intervalles ouverts, donc **ouvert** ; et alors $\operatorname{Int}A=A$.
> **Contrôle** : avant de chercher une suite, **regarder la forme** de l'ensemble (crochets ouverts partout ? inégalités strictes ?) et **tester un terme** de la suite (ex. $n=4$).

> [!WARNING] 18. Adhérence dans $\mathbb R^2$ : n'ajouter qu'un seul point (séance du 17 novembre)
> ❌ $A=\{x\ge0,\ y>0\}$ : « $A\cup\{(0,0)\}\subset\bar A$ » alors que le candidat est $\{x\ge0,\ y\ge0\}$.
> ✅ Les points ajoutés sont **toute la demi-droite** $(a,0)$, $a\ge0$ : $(a,\frac1n)\in A\to(a,0)$.
> **Contrôle** : lister « candidat moins $A$ » en entier (tester un point comme $(1,0)$).

> [!WARNING] 19. Intérieur : mettre l'inclusion à l'envers (séance du 17 novembre)
> ❌ « $G=\{x>0,y>0\}$ est ouvert et **contient** $A$. »
> ✅ $G$ est ouvert et **contenu dans** $A$. Chaîne à retenir : $\operatorname{Int}A\subset A\subset\bar A$ (adhérence : le candidat contient $A$ ; intérieur : il est contenu dans $A$).

> [!WARNING] 20. Mauvaise fonction pour l'image réciproque (séance du 17 novembre)
> ❌ $\pi_1(x,y)=x+1$ : alors $\pi_1^{-1}(]0,+\infty[)=\{x>-1\}$, pas $\{x>0\}$.
> ✅ Garder $\pi_1(x,y)=x$, $\pi_2(x,y)=y$ ; seul l'intervalle change : $[0,+\infty[$ (fermé) pour l'adhérence, $]0,+\infty[$ (ouvert) pour l'intérieur.

> [!WARNING] 21. Se tromper sur les points de $A$ hors du candidat intérieur (séance du 17 novembre)
> ❌ « Les points de $A$ hors de $G$ sont les $(a,0)$ » — mais $(a,0)\notin A$ (il faut $y>0$).
> ✅ Comparer les conditions : $A$ permet $x=0$, $G$ non : ce sont les $(0,a)$, $a>0$ ; suite $(-\frac1n,a)\notin A\to(0,a)$.

> [!WARNING] 22. Frontière à l'envers (séance du 8 décembre)
> ❌ « $\operatorname{Fr}A=\operatorname{Int}A\setminus\bar A$ » — c'est toujours $\emptyset$ car $\operatorname{Int}A\subset\bar A$.
> ✅ $\operatorname{Fr}A=\bar A\setminus\operatorname{Int}A$ : le « grand » moins le « petit ».
> **Contrôle** : chaîne $\operatorname{Int}A\subset A\subset\bar A$ ; on enlève toujours le plus petit du plus grand.

> [!WARNING] 23. « Inégalité triangulaire » pour transférer une convergence entre normes (séance du 8 décembre)
> ❌ Invoquer l'inégalité triangulaire.
> ✅ Remplacer $x$ par $x_n-\ell$ dans $\|x\|'\le\beta\|x\|$ puis encadrer : $0\le\|x_n-\ell\|'\le\beta\|x_n-\ell\|\to0$.

> [!WARNING] 24. « La réunion de deux connexes est connexe » (sujet type n°2, 13 décembre — 3e fois)
> ❌ Répondre VRAI.
> ✅ FAUX : $[0,1]\cup[2,3]$. Vrai **seulement** s'ils ont un point commun.
> **Contrôle** : chaque fois que j'écris « réunion de connexes », j'écris le point commun juste après.

> [!WARNING] 25. « Non bornée, donc pas métriquement équivalente » (sujet type n°2)
> ❌ $\delta(x,y)=|x^3-y^3|$ : « $\delta(n,0)=n^3\to\infty$, non bornée, donc pas équivalente ». Mais $|x-y|$ est aussi non bornée !
> ✅ Comparer le **rapport** : $\frac{\delta(n,0)}{d(n,0)}=n^2\to\infty$, donc aucun $\beta$ avec $\delta\le\beta d$.
> **Contrôle** : la règle « bornée / non bornée » ne marche que si **l'une est bornée et l'autre non**.

> [!WARNING] 26. Justifier la séparation par la continuité (sujet type n°2)
> ❌ « $x^3=y^3\iff x=y$ car $\sqrt[3]{\cdot}$ est continue ».
> ✅ Car $t\mapsto t^3$ est **injective** (strictement croissante) sur $\mathbb R$.

> [!WARNING] 27. Écrire une inclusion fausse pour « borné » (sujet type n°2)
> ❌ « $D$ est contenu dans $C$ » (le diamètre n'est pas dans le cercle).
> ✅ « $Z\subset[-2,2]^2$ car $|x|,|y|\le2$ sur chaque morceau ».

## Distances, continuité

> [!WARNING] 13. Affirmer l'étape clé sans la prouver
> ❌ « $\inf(1,d(x,y)+d(y,z))\le\inf(1,d(x,y))+\inf(1,d(y,z))$ » écrit sans justification.
> ✅ C'est justement ce qu'il faut démontrer : **deux cas** (un des termes $\ge1$, ou aucun).
> → [[topo-montrer-distance]]

> [!WARNING] 14. « $|g|\le1$, donc $g$ n'est pas continue »
> ❌ Une majoration par une constante ne prouve rien.
> ✅ Une suite $u_n\to(0,0)$ avec $g(u_n)\not\to g(0,0)$ : $g(\frac1n,0)=1\not\to0$.
> → [[topo-continuite-deux-variables]]

> [!TIP] Mes 6 réflexes de contrôle
> 1. Adhérence : **deux inclusions**, la seconde dit « fermé qui contient $A$ ».
> 2. « Réunion de fermés » : **finie** ?
> 3. Chaque point choisi : je vérifie **toutes** les conditions de l'ensemble (signe, stricte/large).
> 4. « Fermé borné ⟹ compact » : seulement **dans $\mathbb R^n$**.
> 5. Pour « pas continue / pas ouvert / pas fermé » : **une suite**, pas une majoration.
> 6. Aucune question vide.

## 🔗 Liens

- [[topo-montrer-pas-ouvert-pas-ferme]] · [[topo-calculer-interieur-adherence-frontiere]] · [[topo-vrai-faux-classiques]] · [[topo-exercices-types-corriges]]
