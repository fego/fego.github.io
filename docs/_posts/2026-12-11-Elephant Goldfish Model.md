---
layout: notes
title: Notes sur la méthode Elephant Goldfish Model
date: 2026-12-11 00:00:00 +0100
categories: notes_de_lecture
---
Voici mes notes sur l'article [Elephants, Goldfish and the New Golden Age of Software Engineering](https://drensin.medium.com/elephants-goldfish-and-the-new-golden-age-of-software-engineering-c33641a48874) de David Rensin. 
J'ai découvert ce concept en assistant à une présentation d'antigravity faite par Google. 
En creusant je suis tombé sur cet article qui en explique en partie le fond. 

Dans mes notes je partage ce qu'il présente dans l'article, moins ce que j'ai observé dans [l'implémentation](https://github.com/google/elephant-goldfish-model), que je suis en train d'évaluer. 

# Intro 
Pour présenter sa méthode il commence par un exemple d'usage typique d'un LLM avec l'achat d'une voiture sur internet via un ChatBot. 
On a naturellement tendance à faire un prompt qui demande à l'IA de nous faire un rapport pendant X minutes en lui donnant assez peu d'éléments en entrée. 
On l'utilise comme un chercheur et on ne va pas s'en servir comme un interrogateur. 
Pour être efficace, il faut demander à l'IA, avec les inputs que l'on a déjà identifiés de notre côté, de creuser le besoin, de mieux le définir. 
Ce n'est pas l'IA qui cherche les éléments, elle nous interroge pour les découvrir. 
L'IA nous oblige à rendre les choix explicites et exhaustifs.  
Donc dans un premier temps on a une discussion avec le LLM qui nous questionne dans le but d'avoir une description approfondie du problème. 
On peut finir avec 2/3 pages de description du problème à résoudre. 

Le prompt avec lequel il illustre cela : 
> I want to buy a new car. Since this will cost me a lot of money it’s very important that I make an informed and well reasoned decision. I have thought about my needs for this new car but I am certain that I am missing critical aspects. I will tell you what I’ve come up with so far and your job is to keep asking me clarifying questions until I tell you to stop. Our job together is to explore all of the important edges of this decision. Please continue to question my assumptions and force me to clarify important points until I tell you we are done. Here is what I’ve come up with so far: \<INSERT EARLIER PARAGRAPH HERE\>

Pour s'assurer de l'utilité et aussi la véracité de la proposition de solution du modèle on doit avoir une grille d'évaluation de la réponse. 
Pour ça, dans la même session, on va enchaîner en lui demandant les critères qui nous permettront d'évaluer le rapport qui sera créé à la troisième étape. 
Là encore on doit rester très engagé dans la conversation, et critique. 
Cette évaluation doit guider la dernière étape de façon claire et sans ambiguïté car avec la description du problème, ce seront tous les éléments dont va disposer l'agent qui fera la recherche. 

La dernière étape consiste à lancer la résolution du problème. 
On envoie notre input sur le problème qu'on a défini à l'étape 1, puis on joint aussi les éléments de la deuxième étape permettant d'évaluer le rapport final. 
On met le modèle en mode Deep Research dans une nouvelle session et hop. 
Le résultat sera bien plus pertinent qu'une simple recherche sans cadre. 

L'humain fait les choix, l'IA pose les questions.  
Les modèles d'IA, au moment où il écrit l'article (et moi ces notes), ne sont pas capables de jugement. 
Ils produisent des mots qui en donne l'illusion. 
Il ne faut pas leur déléguer ce jugement. 
Ni dans l'achat d'une voiture, ni dans le développement logiciel. 

A noter qu'avec l'IA, on développe beaucoup plus de choses. 
On a beaucoup plus de production qu'avant, mais on a potentiellement aussi beaucoup plus d'erreurs générées aussi. 
EGM adresse ce problème. 
On garde la vitesse proposée par l'IA, et sans perdre en qualité. 

Aussi, toutes les décisions qui sont prises normalement au moment de rédiger du code ne sont plus prises par des humains. 
Pour lui il faut les remonter au moment du design. 
Sinon, ce sont des décisions qui vont nous échapper. 
Or nous sommes responsables de ce qui est produit. 
Ce qui nécessite que l'on comprenne ce qui est fait. 
Que l'on soit capable de l'expliquer. 
C'est ce que permettent les documents de conception. 

> _Design is the new code_. 

Le design c'est l'artefact que l'humain comprend et dont il est responsable. 

# EGM
La méthode, phase par phase, étape par étape. 
_Elephant Goldfish Model_. 

![L'éléphant]({{ site.url }}/assets/images/elephant.jpg)  
[Source](https://www.lesmachines-nantes.fr/wp-content/uploads/2024/01/elephant_cover.jpg)

Note : les étapes / _steps_ sont celles de l'article, mais le découpage me parait parfois un peu bizarre. 

## Phase 1 - Faire grandir l'éléphant. 
C'est du co-design de la fonctionnalité et des critères d'évaluation. 

### Step 1
On pointe vers des documents ou des sources et on demande une description de haut niveau au modèle pour voir s'il part d'une bonne compréhension. 
Et si jamais ce n'est pas le cas, on corrige tout de suite pour être sûr que nos fondations sont solides. 
Le but de cette étape : vérifier que le contexte est bon. 

Les input sont selon les cas :
* les docs de design déjà présents si on en a
* des fichiers README que l'on fait générer préalablement
* du code source
* ou rien, si on démarre un nouveau projet :) 

Pourquoi des fichiers texte et pas le code directement ? 
Car c'est plus synthétique, optimal en token. 
Les fichiers README agissent comme une carte compressée du code. 

### Step 2
On focus sur la discussion. 
On veut une description approfondie du problème, du besoin.
On discute autant que nécessaire avec le LLM. 
On bloque bien l'écriture de code parce que les modèles ont tendance à vouloir tout rédiger. 

### Step 3
Recadrer le modèle s'il devient sycophantique. 
Note : en soit ce n'est pas vraiment une étape. 
On le fait pour tous les échanges qui en seraient victime. 

### Step 4 
Une fois qu'on a la description qui est figée, on commence à débattre de la solution. 
L'IA fait des propositions avec des diagrammes, du pseudocode, on échange, on corrige. 
On commence à arriver vraiment à parler d'implémentation. 

On challenge les réponses, on demande des clarifications. 
C'est un moment qui peut vraiment durer longtemps, cette partie-là.
De son expérience ça peut durer plusieurs heures, voire plusieurs jours pour des sujets complexes. 

À la sortie de cette étape on a une session remplie avec le besoin. 
Mais pas encore de document. 

> The goal here is to co-design the feature and the evaluation criteria _before a single line of code is written_. 

## Phase 2
> Now we create the markdown document that will serve as the absolute source of truth and the guardrails for the code.

A cette phase on écrit ce qui a été décidé. 
On est toujours dans la même session, l'éléphant. 
Elle a tout le contexte des échanges. 
C'est la rédaction du document de design. 

_Note : dans l'implémentation c'est différent, il y a bien un document pour la phase 1 (concepts_brief.md)._
_Ce qui parait assez logique, pour ne pas exploser le contexte._

_ReNote : Il n'a pas mis de step pour cette phase, bizarre_. 

A cette phase on demande : 
* la description du problème en trois / cinq phrases. 
* le plan technique, une explication grosse maille des composants. 
  On peut demander un diagramme (_note : par exemple le niveau 1 et 2 de C4_)
* on documente les alternatives qui ont été dégagées en phase 1, on les cite avec la raison du rejet, mais on ne les développe pas. 
* on détaille l'implémentation. 
  C'est la plus grosse partie du doc . 
  Étape par étape, avec tous les fichiers qui vont être modifiés et pourquoi on veut modifier ces fichiers. 
  Pour lui, c'est vraiment très important pour garder le cap lors de l'implémentation, éviter que le modèle s'égare. 
  
_Note : je n'ai pas trouvé dans l'article de trace des critères d'évaluation qui sont décrit dans l'intro et qui devraient servir à évaluer le résultat (des tests par exemple)._ 
_Par contre c'est bien pris en compte dans l'implémentation d'EGM._ 

## Phase 3
La phase 3, c'est ce qu'il appelle l'utilisation des poissons rouges (goldfish).
Le but : valider ce qui a été produit auparavant, le tester, faire une revue critique. 

### Step 5
_Note : l'auteur reprends la numérotation des étapes, je ne sais pas pourquoi._ 

But : faire un test de compréhension.  
On est dans une nouvelle session. 
On charge le design et on demande à l'IA de nous expliquer de quoi on parle. 
On vérifie qu'on parle bien de la même chose. 
Ce qui est compris. 
Si on se rend compte que quand on pose cette question, le modèle nous répond des bêtises, c'est qu'il faut modifier et améliorer le document. 

### Step 6
But : faire une revue critique.  
On a un poisson rouge qui fait une revue critique du document. 
On lui demande de recommencer tant qu'il a des choses intéressantes à nous dire. 
Comme il a toujours des choses à dire il faut filtrer, on ne prend pas tout pour argent comptant. 

### Step 7
On demande à un nouveau poisson rouge si tout est bon pour lui pour démarrer l'implémentation. 
On ajoute les éléments manquants 

Avant de passer à l'implémentation, on montre ça à une autre personne pour relecture (_note : une petite mob review ?_). 

## Phase 4 
### Step 8 
L'implémentation. 
On donne le document à une nouvelle session pour l'implémentation 

### Step 9 
La revue de code, volontairement méchante pour éviter la sycophantie. 

# Quelques considérations diverses
Quand on a un énorme monolithe que fait-on pour démarrer ? 
Pour lui il faut préparer le terrain avec des fichiers README qui documentent le code. 
A faire uniquement la première fois. 
Ce sont des guides à mettre en place pour aider l'analyse. 
Dans l'outil EGM c'est la skill `/egm-bootstrap` qui fait ça. 

Les documents de design restent dans le temps. 
Ils doivent être maintenus à jour (dans l'outil c'est `/egm-drift-report`). 
_Note : je suis curieux de voir ça sur le long terme, il faut certainement une grosse rigueur d'équipe pour que ça reste cohérent, utilisable_. 

Ces documents sont utiles aussi pour un onboarding. 

Pour l'outil, c'est par là plus d'infos: 
* https://opensource.googleblog.com/2026/10/introducing-elephant-goldfish-model-plugin.html
* https://egm.dev/
* https://github.com/google/elephant-goldfish-model

Je reviens en parler plus tard, peut-être. 

# My 2 cents
Lutter contre le désengagement auquel nous invitent les LLMs est un sujet bien documenté et étudié. 
Car ses effets sont certainement très dangereux, tant personnellement que professionnellement. 
La méthode de David Rensin nous met sur des rails, mais à nous de rester vigilants. 
Il reste possible de dérailler et de se contenter d'appuyer sur "entrée" à tout moment. 
Et si la documentation produite est très utile pour les humains et les LLMs, il me parait aussi encore important d'avoir des tests lisibles et de qualité, comme le développe Adam Torhnill sur [son blog](https://adamtornhill.substack.com/). 
Ce sont ces tests qui restent aujourd'hui la preuve la plus rapide à consulter pour être sûr que ce qui a été demandé dans le document de conception a été correctement implémenté. 
Si on se base uniquement sur la lecture du document de conception, on prend un risque très élevé de livrer un comportement non souhaité. 
Donc personnellement je lis toujours à minima les tests (que je rédige parfois complétement), et souvent aussi le code, selon le risque. 

David Rensin développe son point de vue à ce sujet dans [un autre article](https://drensin.medium.com/judgment-is-the-job-068bebf235a4) récemment publié dont je vous recommande la lecture. 
Un extrait : 

> 1. You are accountable for the output  
> 2. In order to be accountable, you must be able to govern the process that creates the output. After all, how can you reasonably expect to be accountable for a process over which you have no control?  
> 3. In order to govern a system you must have a pretty good understanding of how it works because to govern a system means, most importantly, being able to predict how it will behave. Do you have to understand it down to the atoms? No. But you do need to understand it well enough to be able to accept responsibility for it. (eg: driving a car)  
> 4. The best way to understand a software system is to read the artifact the AI created for you (eg. the code, the doc, the spreadsheet, etc).  
> 5. The best way to confirm your understanding is to explain it to someone else in plain language with no notes and to answer a few follow questions — also in plain language.

Une question reste ouverte sur la granularité des fonctionnalités que l'on conçoit. 
Si on fait des pas trop grands, on prend des risques. 
On peut aller dans la mauvaise direction comme au temps du _waterfall_. 
Et plus on va loin, plus on a une complexité importante. 
C'est donc une décision qui reste aussi à la charge de l'humain. 
Décider de la taille de l'incrément. 
En fonction de la réversibilité et de l'incertitude. 