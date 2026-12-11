# Questionnaire de début de module

**Module :** UE 702a, Conception avancée (design patterns, principes SOLID) et Développement orienté test et refactoring (test unitaire, mock)
**Formation :** Master MIASHS, parcours ICE-LD (Ingénierie continue pour les écosystèmes logiciels et données), Université Toulouse - Jean Jaurès

Ce questionnaire sert à mieux connaître votre parcours, ce que vous savez déjà et ce que vous attendez du module. Il n'est pas noté. Répondez le plus honnêtement possible : une réponse « je ne sais pas » est une information utile.

Les réponses sont utilisées uniquement pour préparer le module. Ne mettez pas de données sensibles (santé, situation familiale, opinions).

---

## 1. Identité

- Nom et prénom : Victor Jockin
- Adresse e-mail (université) : victor.jockin@etu.univ-tlse2.fr
- Année : [X] M1 &nbsp;&nbsp; [ ] M2
- Groupe de TD (si connu) :

Présent au cours du 11 décembre 2026 de 14h à 18h.

## 2. Parcours

- Diplôme d'entrée (licence, BUT, école, autre) et année d'obtention : BUT
- Parcours précédent en informatique (formation, stages, alternance) : BUT Informatique, 2 stages (Vectory3 aux Pays-Bas et IRIT)
- Avez-vous déjà travaillé en entreprise dans le développement logiciel ? [X] Oui &nbsp;&nbsp; [ ] Non
  - Si oui, durée et type de poste : Stagiaire développeur Python pendant 2 mois à Vectory3), puis 4 mois à l'IRIT
- Entreprise d'alternance ou de stage actuelle (secteur et taille, si vous le souhaitez) : En recherche
- Rythme d'alternance : 3 semaines à l'université, 6 semaines en entreprise. Ce rythme pose-t-il une contrainte particulière pour le suivi du module ? :

## 3. Langages et outils

1. **Niveau par domaine.** Indiquez votre niveau dans chaque domaine : **0** = jamais utilisé, **1** = notions, **2** = pratique régulière, **3** = à l'aise, je peux enseigner.

   | Domaine                                     | Niveau (0-3) | Commentaire |
   | ------------------------------------------- | ------------ | ----------- |
   | Programmation orientée objet                | 2            |             |
   | Java                                        | 2            |             |
   | C# / .NET                                   | 1            |             |
   | TypeScript / JavaScript                     | 2            |             |
   | Python                                      | 2            |             |
   | Tests unitaires                             | 1            |             |
   | TDD (développement piloté par les tests)    | 1            |             |
   | Git et travail en équipe                    | 2            |             |
   | Docker / conteneurs                         | 1            |             |
   | API REST / HTTP                             | 1            |             |
   | UML et modélisation                         | 1            |             |
   | Bases de données relationnelles             | 2            |             |
   | Messagerie (RabbitMQ, Kafka, ou équivalent) | 0            |             |
   | Cloud (AWS, Azure, GCP, ou équivalent)      | 0            |             |

2. **Autres langages ou outils.** Ajoutez ceux que vous utilisez.

   | Langage ou outil | Niveau (0-3) | Commentaire |
   | ---------------- | ------------ | ----------- |
   | AsciiDoc         | 2            |             |
   |                  |              |             |
   |                  |              |             |

## 4. Patrons et architectures

1. **Connaissances.** Indiquez ce que vous connaissez déjà, même vaguement.

   | Notion                                                                     | Connue ? (Oui / Un peu / Non) | Où l'avez-vous rencontrée ? |
   | -------------------------------------------------------------------------- | ----------------------------- | --------------------------- |
   | Patrons de conception (GoF) : fabrique, singleton, observateur, stratégie… | Oui                           |                             |
   | Injection de dépendances / inversion de contrôle                           | Un peu                        |                             |
   | Architecture en couches, MVC                                               | Oui                           |                             |
   | Monolithe modulaire                                                        | Un peu                        |                             |
   | Architecture hexagonale (ports et adaptateurs)                             | Un peu                        |                             |
   | Vertical Slice Architecture                                                | Non                           |                             |
   | CQRS                                                                       | Non                           |                             |
   | Event sourcing                                                             | Non                           |                             |
   | Architectures événementielles, bus de messages                             | Un peu                        |                             |
   | Principes SOLID                                                            | Oui                           |                             |
   | Clean code                                                                 | Oui                           |                             |
   | Pyramide de tests, tests d'architecture                                    | Non                           |                             |

## 5. Ce que vous avez déjà mis en pratique

Écrivez vos réponses sous chaque « Réponse : ». Vous pouvez continuer sur plusieurs lignes, en les indentant de 4 espaces.

- Décrivez en quelques lignes un projet, un code ou une architecture que vous avez conçu ou fait évoluer.
  - Réponse : Un framework/moteur de jeu 2D construit sur LWJGL. Regroupera à terme tous les systèmes nécessaires au développement d'un jeu (système d'entités, scripts, rendu et audio, ressources...).
- Langage : 
  - Réponse : Java (LTS 25)
- Taille approximative (lignes de code, nombre de classes, nombre d'utilisateurs) :
  - Réponse : Environ 10 000 lignes actuellement
- Ce qui vous a posé problème :
  - Réponse : La conception des API de sorte à ce qu'elles soient cohérentes et "durables", et l'organisation des classes pour faciliter les ajouts de fonctionnalité et assurer la meilleure maintenabilité d.

## 6. Usage de l'IA

Cochez les cases avec un `x` (`[x]`). Écrivez vos réponses sous chaque « Réponse : », sur plusieurs lignes si besoin, en les indentant de 4 espaces.

- Utilisez-vous des outils d'IA générative (ChatGPT, Claude, Copilot, Cursor, etc.) dans la vie courante ?
  - [ ] Jamais
  - [ ] Parfois
  - [X] Souvent
  - [ ] Tous les jours
- Et pour vos études (rédaction, compréhension de cours, révisions) ? Lesquels et pour quoi faire :
  - Réponse :
- Dans le développement logiciel, que faites-vous avec l'IA ?
  - [ ] Compléter du code
  - [X] Générer des fonctions ou des classes
  - [X] Écrire des tests
  - [X] Refactorer
  - [X] Expliquer du code existant
  - [X] Déboguer
  - [ ] Utiliser un agent de codage autonome
  - [ ] Rien de tout cela
- Votre entreprise d'alternance encadre-t-elle l'usage de l'IA (outils autorisés, interdits, règles de confidentialité) ?
  - Réponse :
- Comment vérifiez-vous le code produit par une IA avant de l'utiliser ?
  - Réponse : En le relisant, en cherchant des références (des projets qui utiliseraient des principes similaires par exemple) et en questionnant l'IA sur la pertinence du résultat produit.
- Un exemple où l'IA vous a fait gagner du temps :
  - Réponse : À titre personnel, je trouve l'IA très efficace pour ce qui est d'identifier des paradigmes de programmation ou d'architecture pouvant répondre à un besoin défini. Elle me permet souvent d'avoir une vue d'ensemble des possibilités avant de coder.
- Un exemple où l'IA vous a fait perdre du temps ou vous a induit en erreur :
  - Réponse : Sur certaisn outils ou langages spécifiques, AsciiDoc par exemple, certaines IA hallucinant et inventent des fonctionnalités pour tenter de répondre aux questions que je pose. Je me suis parfois retrouvé à tester 10 propositions de l'IA et aucune ne fonctionnait, et je n'aurai pas perdu ce temps si elle m'avait simplement dit que ce que je cherchais à faire était tout simplement impossible.
- Selon vous, comment l'IA va-t-elle changer les métiers du logiciel (développeur, architecte, testeur, data) d'ici 5 ans ?
  - Réponse : Je pense que l'IA devrait permettre aux développeurs de produire du code plus rapidement et de concevoir des architectures plus adaptée aux besoins car disposant de toutes les ressources auxquelles l'IA a accès. Il faudra toujours des développeurs pour encadrer les décisions prisees par une IA, autant en terme de conception que de développement, et je pense que l'IA devrait devenir un exécutant, plus qu'un développeur à part entière. J'espère enfin que le développeur ne devra pas se résoudre à devenir un simple auteur de prompts.
- Quelles compétences deviennent plus importantes, lesquelles moins ?
  - Réponse : La compréhension des concepts de développement logiciel, la connaissance du plus large panel d'outils, de frameworks et de langages, ainsi que l'acquisition de bases dans les domaines annexes (base de données, réseau, système...) resteront selon moi primordiales pour être un bon développeur. En revanche, il est évident que connaitre sur le bout des doigts toutes les méthodes et APIs proposées par un langage ne sera plus aussi pertinent qu'aujourd'hui.
- Souhaitez-vous que le module intègre l'IA (par exemple l'utiliser pour générer des tests ou refactorer, puis critiquer le résultat) ?
  - [X] Oui
  - [ ] Non
  - [ ] Sans avis

## 7. Attentes

- Qu'attendez-vous de ce module ? (trois points au maximum)
  - Attente 1 : En apprendre davantage sur les paradigmes d'architecture et la conception de logiciels
  - Attente 2 :
  - Attente 3 :
- Quelle utilisation professionnelle prévoyez-vous des patrons et architectures vus en cours ?
  - Réponse : Appliquer ces patrons et architectures dans le cadre professionnel serait l'idéal : )
- Un sujet que vous voudriez absolument voir traiter :
  - Réponse :
- Un sujet que vous voudriez éviter :
  - Réponse :
- Préférez-vous des exercices plutôt :
  - [ ] en binôme
  - [X] seul
  - [ ] indifférent

## 8. Pour finir

- Une question que vous vous posez sur le sujet :
  - Réponse :
- Autre chose que l'enseignant doit savoir sur votre situation pour bien vous accompagner ?
  - Réponse : Tiers-Temps pour les examens (handicap visuel)

---

Merci. Vos réponses permettront d'ajuster le rythme et les exemples du module.
