# ADR-0004 — Frontières mixtes avec `drh-fpt` et élus hors périmètre

**Statut** : accepté
**Date** : 2026-12-07

## Contexte

La frontière avec `drh-fpt` (`SKILL.md` §5.5) est formulée par objet
statutaire : ce qui touche au droit individuel d'un agent part chez `drh-fpt`,
ce qui touche à l'enveloppe, au coût et à l'imputation reste ici. Un retour
d'usage a montré trois sujets qui mêlent les deux métiers et que ni l'un ni
l'autre skill ne nommait : la rémunération versée à tort, les remboursements
sur charges de personnel, le plan d'économies sur la masse salariale. Un
quatrième sujet, les indemnités de fonction et les frais des élus, n'était
réclamé par aucun skill.

## Décision

1. **Nommer les trois cas mixtes dans le tableau §5.5**, chacun coupé au même
   endroit que la règle générale : le titre, l'imputation, l'inscription et le
   cadrage restent ici ; la qualification, les délais, la constitution des
   dossiers et le chiffrage des mesures partent chez `drh-fpt`.
2. **Traiter ici les atténuations de charges de personnel** en ce qu'elles
   ont de budgétaire et comptable (`references/execution-recette.md` §5.10),
   sans écrire aucune règle statutaire ou sociale : subrogation, délais de
   réclamation et régime selon l'affiliation sont nommés et renvoyés.
3. **Déclarer hors périmètre le régime des indemnités de fonction et des
   frais des élus** (`SKILL.md` §1 et §5.6), plutôt que d'ouvrir une branche :
   le régime part vers `recherche-juridique` ; l'inscription budgétaire et
   l'imputation restent ici. `drh-fpt` porte la déclaration symétrique.

## Ce qui ne change pas

- Les deux garde-fous (§5.2, §5.3), ni leur texte ni leur priorité.
- Le régime des valeurs chiffrées (ADR-0003) : seul le numéro d'un chapitre
  globalisé est écrit, lu dans l'instruction et daté ; aucun numéro de compte
  détaillé.
- La règle « une frontière ne s'illustre pas ».

## Conséquences

- La nouvelle frontière fait de cette version une mineure (1.1.0).
- Le skill ne dit pas où imputer le remboursement d'un assureur statutaire :
  les passages lus de l'instruction ne le fixent pas.
- Non mesuré : aucun cas de la suite ne couvre ces frontières. Un cas mixte
  (analyse d'une baisse des remboursements, avec bascule vers `drh-fpt` pour
  les dossiers) est à ajouter avant de s'y fier.
