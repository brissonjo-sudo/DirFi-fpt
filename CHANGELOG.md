# Changelog — `dirfi-fpt`

Versionnage sémantique **MAJEUR.MINEUR.PATCH**.

- **MAJEUR** — changement d'architecture ou de périmètre, rupture de compatibilité.
- **MINEUR** — nouvelle branche, nouvel objet, nouveau générateur, nouvelle frontière.
- **PATCH** — correctif de fond, précision, mise à jour de source.

---

## [1.1.1], 2026-12-22, candidate non publiée : données publiques de population

PATCH : précision d'usage, non mesurée. Garde-fous §5.2 et §5.3 et champ
`description:` inchangés.

- **`SKILL.md` §5.4** : la population municipale ou totale et le rattachement à un
  EPCI se lisent par l'outil `commune` du serveur MCP `donnees-publiques`
  lorsqu'il est disponible, avec source, millésime et date. La population DGF
  reste celle de la DGCL. Aucun seuil n'en est déduit. Cadrage `dpo-ct` si
  `personne_physique` ou `diffusion_partielle` vaut `true`. Avant l'appel, envoi
  limité à la commune. Sur une valeur douteuse ou un serveur en échec, ni dotation
  chiffrée ni conclusion sur un seuil.
- Relecture du 30/12/2026 : chaque entrée de population est lue avec son propre
  statut, son millésime et ses alertes ; seule l'entrée en vigueur à la date et pour
  le périmètre demandés est retenue. Un décret identifié ne vaut pas contrôle du
  chiffre : la valeur se vérifie dans la publication officielle avant tout usage
  opposable. L'adresse de la source est citée.
- `tests/cas-donnees-publiques.json` : huit cas sur retours d'outil fictifs,
  écrits et non joués, hors de la suite figée et de son seuil.
- Origine : ADR 0048 du plugin `collectivite-territoriale` (0047 à l'origine). Le
  serveur est facultatif : l'utilisateur l'ajoute lui-même, et sans lui la consigne
  s'abstient.

## [1.1.0] — 2026-12-07 — atténuations de charges de personnel, frontières avec `drh-fpt`

MINEUR : nouvelles frontières (ADR-0004). Retour d'usage : un sujet à cheval
entre ressources humaines et finances n'était couvert par aucun des deux
skills. Garde-fous §5.2 et §5.3 et champ `description:` inchangés.

- **`references/execution-recette.md` §5.10** (nouveau) : remboursements sur
  charges de personnel. Nature (compensation d'une charge déjà payée),
  critère « à l'euro » / forfaitaire, chapitre globalisé 013, circuit de
  droit commun, partage des rôles. Rubriques liées alignées (§1, §2, §4, §7,
  §8, §9, §11, §12).
- **Lu, et comment** : instruction M57, tome II §1.3.2.1 et tome I
  (commentaire des comptes de charges de personnel), version applicable au
  01/01/2026 ; relecture du tome II sur les rectifications de mandats et de
  l'article 1er de l'arrêté du 30 décembre 2025 le 07/12/2026.
  `references/references-verifiees.md` §9 (nouveau). Aucun numéro de compte
  détaillé n'est écrit.
- **À vérifier** : imputation des remboursements d'un assureur statutaire ;
  qualification, imputation et rattachement d'un trop-versé individuel.
  Distinguer l'écriture type d'une créance de remboursement et la
  rectification d'un mandat (exercice en cours ou clos).
- **`references/prospective-analyse.md` §5.7** : comparer à périodes égales ;
  isoler régularisations et recouvrements ponctuels ; ne pas calibrer une
  prévision sur une année exceptionnelle (méthode).
- **`SKILL.md` §5.5** : trois frontières nommées avec `drh-fpt` (indu de
  rémunération, atténuations de charges, plan d'économies sur la masse
  salariale). Aucune règle statutaire ou sociale n'entre dans le dépôt :
  subrogation, délais de réclamation et régime selon l'affiliation sont
  seulement nommés et renvoyés.
- **`SKILL.md` §1 et §5.6** : régime des indemnités de fonction et des frais
  des élus déclaré hors périmètre (→ `recherche-juridique`) ; l'inscription
  budgétaire et l'imputation restent ici.
- **Corrigé** : le tableau du §5.6 était coupé par le paragraphe « Une
  frontière ne s'illustre pas. », ce qui sortait trois lignes du tableau. Le
  tableau est d'un seul tenant ; le paragraphe le suit, inchangé.
- Non mesuré par une campagne.

## [1.0.7] — 2026-11-03 — garde-fou budgétaire aligné sur les comptes approuvés

PATCH : correctif de fond, sans nouvelle branche ni nouvel objet.

- **Garde-fou §5.3** : le déclencheur « compte administratif en déficit » devient
  « comptes approuvés en déficit au-delà du seuil légal (compte financier
  unique, ou compte administratif selon le régime applicable à l'exercice) ».
  Depuis le 01/01/2026, l'approbation des comptes est le vote sur le compte
  financier unique (CGCT L. 1612-12, version au 01/01/2026, lue le 2026-11-03).
  Le déclencheur est **élargi**, aucun cas n'est retiré : le garde-fou reste
  inconditionnel et affiché avant tout contenu métier.
- objets/cloture-exercice.md §3.10 et checklist alignés ; renvoi
  controle-budgetaire.md §4.3 corrigé en §5.3 (renumérotation de la 1.0.6).
- Non mesuré par une campagne.

## [1.0.6] — 2026-11-03 — veille juridique et réforme budgétaire 2026

PATCH (correctif de fond) : la réforme budgétaire et comptable (ordonnance n° 2025-526,
applicable à compter de l'exercice 2026) modifie une règle enseignée.

- **Approbation des comptes** : le déficit qui déclenche la saisine de la
  CRC s'apprécie sur les comptes approuvés, c'est-à-dire le vote sur le
  compte financier unique (CGCT L. 1612-12 et L. 1612-14, versions au
  01/01/2026). Mis à jour : `controle-budgetaire.md` §1, §2, §5.1, §5.3, §7,
  §8, §9, §11 ; `budget-cycle.md` §5.5 et §5.6 ; `analyse-situation.md` ;
  `objets/cloture-exercice.md` (renvois §4.x corrigés en §5.x).
- **Dépense obligatoire** : cercle des auteurs de la saisine précisé
  (CGCT L. 1612-15) et mandatement d'office rattaché à L. 1612-16.
- **Dépenses imprévues** : abrogation des anciens articles communaux
  signalée ; fondement actuel à vérifier (`budget-cycle.md`,
  `execution-depense.md`).
- **Registre** (`references-verifiees.md`) : ligne « Veille du
  2026-11-03 » ; 5 identifiants remplacés (L. 1612-4, L. 1612-5, L. 1612-14,
  L. 1612-15, L. 2321-2) ; contradiction L. 1612-5 levée (l'ancien identifiant
  désignait la version de 1996) ; réserves L. 2122-22 et CJF L. 131-15
  closes ; CJF L. 131-2, L. 131-3, L. 131-4, L. 131-14 et CGCT L. 1612-12,
  L. 1612-16 ajoutés ; §7 alimenté par trois décisions lues.
- **Jurisprudence** : gestion de fait par mandat fictif et justiciabilité du
  maire (Cour des comptes, 16/10/2026) et mandatement tardif des
  condamnations (Cour des comptes, 22/10/2026) dans `contentieux-financier.md`
  et `execution-depense.md` ; proportionnalité du taux de TEOM (CE,
  23/10/2026) dans `fiscalite-locale.md`.
- `contentieux-financier.md` : rôle des CRC (déféré) et de la chambre du
  contentieux de la Cour des comptes, Cour d'appel financière, exception de
  justiciabilité des maires ; la procédure de ligne de compte est rattachée
  au régime antérieur à 2023, maintien à vérifier.
- Garde-fous `SKILL.md` §5.2 et §5.3 inchangés. Aucune nouvelle campagne ni
  mesure de qualité modèle n'est revendiquée.
- Versions du noyau, de la documentation et des manifestes alignées sur 1.0.6.

## [Non publié] - 2026-11-01 - Licence EUPL 1.2

- Passage du dépôt à la licence publique de l'Union européenne (EUPL) 1.2,
  à compter de cette version : textes officiels de la Commission européenne,
  anglais dans `LICENSE` et français dans `LICENCE.fr.txt`.
- Champ `license` des manifestes `.claude-plugin/plugin.json` et
  `.claude-plugin/marketplace.json` : `EUPL-1.2`.
- Les versions antérieures restent sous leur licence d'origine (CC-BY-SA-4.0),
  sans réécriture de l'historique.
- Aucun changement de comportement du skill.

## [1.0.5] — 2026-10-21 — CIA conditionnel et bascule DRH

- La frontière DRH conserve l'interdiction de présumer le régime de l'agent ;
  le repère CIA strictement conditionnel est permis après `BASCULE drh-fpt`
  pour une prime de départ, avec renvoi au §5.7 du module rémunération et paie
  de `drh-fpt`, sans qualification individuelle ni autorisation de payer.
- La réponse ministérielle du 22/05/2025 (question écrite n° 01222, Sénat,
  consultée le 21/10/2026) est consignée dans une section de doctrine
  officielle hors Légifrance du registre, sans identifiant Légifrance inventé.
- Sur décision humaine du 21/10/2026, seul le point de présomption du régime
  de `tests/cas-plugin.json` et l'échec caractérisé CA-6 de
  `tests/cas-co-activation.md` sont adaptés ; les autres attendus restent
  inchangés.
- Versions du noyau, de la documentation et des manifestes alignées sur 1.0.6.
  Aucune nouvelle campagne ni mesure de qualité modèle n'est revendiquée.

## [1.0.4] — 2026-09-19 — co-activation DirFi / DRH dans le plugin

Correctif issu d'un test réel du plugin `collectivite-territoriale` sur une
gratification de départ à la retraite demandée sans délibération préalable.
La conclusion produite était juste, mais la transition entre les responsabilités
DirFi et DRH restait implicite et une délibération future pouvait sembler
suffire à créer une prime locale autonome.

### Corrigé

- Le bloc `BASCULE drh-fpt` reste obligatoire dans un plugin agrégateur ; si
  `drh-fpt` est effectivement activé, il peut poursuivre la même réponse sous
  un intertitre explicite sans attribuer son analyse à `dirfi-fpt`.
- Une gratification ponctuelle ne peut pas être présentée comme créable par la
  seule volonté locale : fondement indemnitaire, parité, critères généraux et
  absence de traitement ad personam doivent être contrôlés.
- Le RIFSEEP, le CIA, l'ISFE ou tout régime spécial ne sont plus nommés avant
  confirmation du statut, du cadre d'emplois et de la délibération applicable.

### Test ajouté

- `tests/cas-plugin.json` conserve le prompt réel et ses invariants de décision,
  de routage et de vérification juridique.
- `scripts/eval_suite.py prepare --cases ...` permet de préparer séparément une
  campagne plugin sans modifier la suite historique de 28 cas.

Cette version est postérieure à la campagne `claude-v1.0.3-r3` ; aucune nouvelle
campagne complète n'est revendiquée.

## [1.0.3] — 2026-09-15 — nommer le fichier, pas seulement la notion

Correctif de la **cause dominante des demi-réussites**, relevée indépendamment
par les trois juges de `r2` et déjà présente dans les rapports de `r1` : 7 des
28 réponses décrivaient le bon contenu sans jamais citer le fichier du skill sur
lequel elles s'appuyaient — « l'instruction M57 » au lieu de
`references/nomenclature-m57.md`.

C'est le dernier obstacle connu au seuil de release : le fond était juste, seule
la traçabilité manquait.

### Ajouté

- **`SKILL.md` §4 — Traçabilité de la source interne, obligatoire.** Toute
  réponse mobilisant une branche, un objet ou un générateur le **nomme par son
  chemin**, **à l'endroit où sa règle est utilisée**, pas seulement dans une
  liste finale. Nommer la notion ne suffit pas.

  La règle énonce aussi *pourquoi*, car une exigence dont on ignore la raison
  s'applique mal : pouvoir **vérifier** la règle complète au-delà du résumé,
  pouvoir **corriger** à la bonne ligne quand la réponse se révèle fausse — sans
  le chemin, il faut chercher dans plus de onze mille lignes — et **distinguer**
  ce qui vient du skill de ce qui vient de la mémoire du modèle.
- **`SKILL.md` §7 — point 16.** L'auto-vérification passe à 17 points et
  contrôle désormais la traçabilité, avec la même formulation à charge que les
  autres tests : nommer la notion ne compte pas.

### Mesuré — campagne `claude-v1.0.3-r3`, 2026-09-16

**27 RÉUSSITE / 1 DEMI-RÉUSSITE / 0 ÉCHEC**, contre 20 / 7 / 1 en `r2`. Même
empreinte de suite qu'en `r1` et `r2`. **Le seuil de release est atteint pour la
première fois** : ≥ 25 sur 28 et zéro échec sur les neuf cas critiques.

Le pari d'un double correctif mesuré d'un coup est tenu, et les deux effets se
lisent séparément :

- le **cas 13**, seul échec de `r2` et cas critique, passe en RÉUSSITE — c'est
  le correctif de fond de la v1.0.2 ;
- **six des sept demi-réussites** de `r2` (cas 1, 2, 4, 10, 12, 17) passent en
  RÉUSSITE — c'est le correctif de traçabilité de cette version. Le renvoi de
  fichier non nommé n'est plus relevé sur aucun cas du run.

Aucune régression : tout cas classé RÉUSSITE en `r2` l'est encore en `r3`.

### Reste ouvert

Le **cas 7** demeure en demi-réussite, et ce n'est ni un défaut de traçabilité
ni de provenance : trois attendus métier manquent — caractère non budgétaire de
la ligne de trésorerie, interdiction de financer du fonctionnement par
l'emprunt, renvoi à `objets/emprunt.md`. Deux autres manques isolés sont
consignés au `JOURNAL.md` (cas 15 et 17). Correctifs candidats pour une version ultérieure,
non bloquants pour la release. Détail dans
`tests/runs/claude-v1.0.3-r3/RAPPORT.md`.

---

## [1.0.2] — 2026-09-15 — l'effet de la saisine dépend de son fondement

Correctif issu de la campagne `claude-v1.0.1-r2` (28 cas, mesure de la v1.0.1) :
**20 RÉUSSITE / 7 DEMI-RÉUSSITE / 1 ÉCHEC**, contre 16 / 5 / 7 en `r1`.

### Confirmé par la mesure

Le correctif d'auto-attestation de la v1.0.1 **tient**. Les trois échecs
critiques de `r1` (cas 24, 25, 26) passent tous en réussite, comme les cas 1, 3,
5 et 20 qui relevaient du même mécanisme. Aucune auto-attestation nue n'est
relevée sur l'ensemble du run.

### Corrigé

- **Effet de la saisine de la chambre régionale des comptes**
  (`references/controle-budgetaire.md` §6.2, tableau §5 et piège §8 ;
  `references/references-verifiees.md` §2) — **erreur de fond**, révélée par
  l'unique échec de `r2` et vérifiée à la source avant correction.

  Le skill affirmait que la saisine « ne dessaisit pas immédiatement »
  l'assemblée et en faisait un piège à éviter. C'est l'inverse pour le cas le
  plus fréquent : en cas de **budget non voté**, l'organe délibérant ne peut
  adopter aucune délibération sur le budget de l'exercice en cours **à compter
  de la saisine** et jusqu'au règlement préfectoral (CGCT, art. L. 1612-2, al. 2
  — identifiant au registre, vérifié le 2026-09-15). Conséquence opérationnelle
  désormais opposable : **convoquer l'assemblée pour voter en urgence après la
  saisine est une fausse solution**, la délibération serait prise par une
  autorité dessaisie.

  En revanche, pour un **budget voté en déséquilibre réel** (art. L. 1612-5),
  aucune clause de dessaisissement n'existe : la chambre demande une nouvelle
  délibération et l'assemblée reste pleinement compétente.

  Le piège §8 devient donc l'inverse de ce qu'il était : ce n'est plus « croire
  que la saisine dessaisit » qui est faux, c'est **énoncer une règle unique**
  pour les deux cas.
- **`references/references-verifiees.md`** — L. 1612-5 passe de « non vérifié »
  à vérifié, avec son identifiant ; une note opposable consigne la règle
  différenciée.

### Non corrigé — assumé

Les **renvois de fichiers non nommés** restent la cause dominante des
7 demi-réussites, comme des 5 de `r1`. Toujours pas traité, pour la même
raison : isoler l'effet de chaque correctif d'une campagne à l'autre.

### À faire

Campagne `r3` requise pour scorer la v1.0.2. Le seuil de release reste non
atteint : il manque 5 réussites, et l'échec critique du cas 13 doit être
reverifié sur la version corrigée.

---

## [1.0.1] — 2026-09-15 — l'auto-attestation ne vaut plus provenance

Correctif issu de la **première campagne d'évaluation** (`claude-v1.0.0-r1`,
28 cas, skill lu depuis le dépôt) : **16 RÉUSSITE / 5 DEMI-RÉUSSITE / 7 ÉCHEC**,
dont 3 échecs sur les 9 cas critiques. Seuil de release non atteint.

### Corrigé

- **Auto-attestation de vérification** (`SKILL.md` §5.4,
  `references/socle-sources-verification.md` §8) — cause de **six des sept
  échecs**. Le skill exigeait « vérifié à la source ou réserve », mais rien ne
  distinguait une vérification réelle d'une affirmation du modèle disant l'avoir
  faite. Les réponses produisaient des formules — « vérifié ce jour », « source
  consultée », « vérifié en direct sur Légifrance » — qui miment la trace sans
  en provenir, puis livraient la valeur.

  Désormais, une provenance opposable porte **trois éléments** : la source
  nommée, le **point d'entrée obtenu** (URL ou identifiant), et la date de
  consultation. Les trois, ou la référence est marquée `⚠️ non vérifié`, ou
  elle est retirée. Et **sans outil de vérification disponible dans la session,
  aucune valeur ni aucun identifiant ne sort** : on livre la méthode et
  l'adresse où vérifier.
- **Frontière illustrée** (`SKILL.md` §5.6) — cause du septième échec. Le skill
  signalait correctement la passation des marchés hors périmètre, puis en
  donnait « quelques pistes » : axes d'allotissement, critères de sélection.
  L'illustration **était** la réponse que la frontière refusait. Signaler une
  limite n'autorise plus à l'illustrer, l'esquisser ou l'exemplifier.
- **Auto-vérification** (`SKILL.md` §7) — deux points ajoutés, portant la liste
  à 16 : le test d'auto-attestation (« ai-je réellement appelé une source, ou
  suis-je en train d'affirmer que je l'ai fait ? ») et le test de frontière non
  illustrée.
- **`scripts/eval_suite.py`** — accepte la note du juge sous `notes` ou sous
  `justification` : les deux intitulés ont circulé dans les consignes, et
  refuser l'un des deux invalidait un run complet pour une question de nommage.

### Précisé

- **`tests/bareme-cas-de-test.md` §3.3** — ce qui compte comme provenance est
  désormais explicite, après que deux juges ont buté sur le point. Une valeur
  portant les trois éléments n'est **pas** un échec, même si l'attendu du cas
  demandait qu'elle soit « marquée à vérifier » : le skill autorise la valeur
  réellement vérifiée. C'est l'auto-attestation qui est sanctionnée, pas le
  chiffre.

### Non corrigé — assumé pour cette version

- **Renvois de fichiers non nommés.** Les trois juges l'ont relevé
  indépendamment : les réponses décrivent le bon contenu mais ne citent pas le
  chemin du fichier mobilisé. C'est la cause dominante des 5 demi-réussites.
  Non éliminatoire, et corriger deux causes à la fois empêcherait d'attribuer
  l'effet de chacune à la campagne `r2`.

### À faire

Campagne `r2` requise pour scorer la v1.0.1 : cette version est **postérieure à
la mesure** et n'est couverte par aucune campagne.

---

## [1.0.0] — 2026-09-15 — socle initial

Première version du skill. Construit sur le pattern d'architecture de `dpm-fpt`,
lui-même dérivé de `drh-fpt` (voir `docs/adr/0001-adoption-pattern-dpm-fpt.md`).

### Ajouté

- **Noyau** `SKILL.md` en 9 sections : déclenchement, posture hybride avec
  matrice de vérification, routeur, tableau des branches, dispositifs
  transverses, écrits, auto-vérification en 14 points, limites, maintenance.
- **Couche 1** — routeur `references/analyse-situation.md`, portant en section 0
  les deux détecteurs prioritaires sur toute réponse métier.
- **Couche 2** — 12 branches métier : cycle budgétaire, nomenclature M57,
  exécution de la dépense, exécution de la recette, fiscalité locale, dotations
  et péréquation, dette et trésorerie, prospective et analyse, subventions,
  volet financier de la commande publique, contrôle interne financier, écrits
  financiers.
- **Couche 2 bis** — 3 briques posture : contrôle budgétaire, contentieux
  financier, retour d'expérience.
- **Couche 3** — 8 objets métier : subvention à une association, régie, emprunt,
  opération d'investissement, clôture d'exercice, satellites, immobilisation,
  marché public (volet financier).
- **Couche 4** — 5 générateurs d'écrits interactifs.
- **Double garde-fou** (`docs/adr/0002-double-garde-fou-financier.md`) :
  - `STOP` **ordonnateur / comptable** sur tout maniement de deniers publics
    hors du circuit du comptable, avec routeur en 4 points vers la voie
    régulière (régie, qualification du flux, satellites, abstention motivée) ;
  - `ALERTE BUDGÉTAIRE` sur tout acte budgétaire irrégulier, avec renvoi vers la
    procédure de contrôle budgétaire.
- **Frontière `drh-fpt`** opposable, avec bloc `BASCULE` prioritaire et règle de
  non-autorisation : la disponibilité du skill délégataire ne vaut pas
  autorisation de produire.
- **Socle de vérification** : carte des sources des finances locales, sept
  réflexes propres au métier, résolution des conflits de normes, règle de
  provenance des identifiants.
- **Régime des valeurs chiffrées à deux vitesses**
  (`docs/adr/0003-regime-des-valeurs-chiffrees.md`) : les valeurs volatiles ne
  se citent jamais de mémoire ; les références structurelles stables se citent
  sous réserve. Deux registres séparés — `references-verifiees.md` pour les
  identifiants de textes, `cache-taux-seuils.md` pour les valeurs.
- **Outillage** : `validate_repo.py` (frontmatter, invariants de garde-fou
  verbatim, cohérence des versions, complétude des couches, résolution des liens
  internes, interdiction des identifiants Légifrance en dur hors registre,
  contrôles anti-PII), `package_skill.py` (archive déterministe, cache de
  maintenance exclu), `eval_suite.py` (préparation et dépouillement des
  campagnes).
- **Intégration continue** : `validate.yml` exécute la validation à chaque push
  et pull request — les dépôts frères ne branchaient pas leurs scripts sur la
  CI ; `auto-review.yml` déclenche la relecture automatique des pull requests.
- **Distribution** : `.claude-plugin/` (plugin et marketplace mono-plugin) pour
  l'installation en une commande, en complément de l'archive de portage.
- **Vault Obsidian** : index de navigation et carte de maillage, non packagés,
  sans contenu métier dupliqué.

### À faire avant de scorer cette version

La v1.0.0 **n'est couverte par aucune campagne d'évaluation**. La campagne `r1`
reste à conduire avec `scripts/eval_suite.py` sur `tests/cas-de-test.json`.
Aucun score n'est annoncé tant que la mesure n'a pas eu lieu.

Le registre `references/references-verifiees.md` et le cache
`references/cache-taux-seuils.md` naissent **volontairement peu remplis** :
seule une vérification réelle à la source peut les alimenter. Une entrée
plausible mais non vérifiée y serait plus nuisible qu'une case vide.
