---
title: "Docker Sandboxes : isoler Claude Code et Codex sans renoncer au mode autonome"
date: 2026-11-29
lastmod: 2026-11-30
draft: false
translationKey: "docker-sandboxes-agents-microvm"

slug: "docker-sandboxes-agents-ia-microvm"

description: "Comment isoler Claude Code et Codex dans des microVM avec Docker Sandboxes ? Retour d'expérience sous Linux et présentation de localvm, un outil open source pour travailler sans montage en écriture et récupérer les modifications via Git."
summary: "J'ai testé Docker Sandboxes sous Linux pour faire travailler mes agents de code en autonomie, sans leur donner accès à mon environnement de travail. L'isolation par microVM est intéressante, mais le montage du projet en lecture-écriture pose encore quelques problèmes de sécurité. C'est ce qui m'a amené à développer localvm. Voici le fonctionnement de l'outil, les résultats de mes tests et les problèmes rencontrés."

author:
  - "Maxime Morel-Bailly"

cover:
  image: "/images/docker-sandboxes/cover-illustration.jpg"
  alt: "Illustration : un portable lance localvm agent claude ; une copie du projet part vers une microVM Docker Sandboxes où Claude Code ou Codex travaille, et le résultat revient en branche à relire. Noyau isolé, aucun montage en écriture, réseau filtré."
  relative: false

tags:
  - "ai-security"
  - "agents"
  - "sandbox"
  - "docker"
  - "linux"
  - "claude-code"
  - "codex"
  - "localvm"

keywords:
  - "docker sandboxes"
  - "sbx"
  - "localvm"
  - "microvm agent ia"
  - "isoler claude code"
  - "isoler codex"
  - "dangerously-skip-permissions"
  - "vibe coding sécurité"
  - "sandbox agent de code linux"
---

J'utilise régulièrement Claude Code et Codex pour développer. Je leur laisse parfois modifier une bonne partie d'un projet, construire les images Docker, lancer les tests et corriger les erreurs. Je n'ai en revanche ni envie de leur donner accès à tout mon poste de travail, ni de valider chacune de leurs commandes.

Jusqu'ici, j'utilisais bubblewrap sous Linux. J'avais d'ailleurs [documenté ma configuration sur Esokia Labs](https://labs.esokia.com/post/sandboxing-claude-code-cli-linux-bubblewrap/). Cela fonctionnait bien, mais il fallait adapter les montages, l'environnement et les scripts en fonction des projets. Pas forcément évident à maintenir ni à partager avec d'autres développeurs.

La préparation de ma présentation à la French Tech Mauritius sur les dangers du vibe coding m'a donné l'occasion de tester Docker Sandboxes. Le produit permet aujourd'hui de faire tourner un agent dans une microVM locale, avec son propre noyau Linux et son propre Docker Engine, sans avoir besoin de Docker Desktop.

C'est très proche de ce que je cherchais, à un détail près : par défaut, le projet reste monté en lecture-écriture dans la VM. Si l'agent modifie mon `Makefile`, un script de `package.json`, un hook Git, la configuration de Claude Code ou un `AGENTS.md`, la modification arrive immédiatement sur mon poste, avant même que j'aie pu la relire. Le prochain `make`, le prochain `npm install`, le prochain commit ou la prochaine session Claude Code exécutera alors ces commandes sur mon poste, avec mes droits. Un `AGENTS.md` modifié, lui, dictera ses consignes au prochain agent qui ouvrira le projet, y compris hors de la VM. L'isolation ne sert alors plus à rien.

C'est ce qui m'a amené à développer [localvm](https://github.com/maxime-morel/localvm), un outil open source qui gère mes environnements Docker Sandboxes et me permet de récupérer le travail des agents sous forme de branches Git. Voici le résultat de mes essais, avec Claude Code et Codex, et les quelques surprises que j'ai eues en cours de route (notamment avec Git).

{{< inline-svg src="images/docker-sandboxes/localvm-overview.svg" caption="En haut, Docker Sandboxes par défaut : le projet est partagé avec la VM. En bas, avec localvm : rien ne revient sur mon poste sans relecture, et c'est moi qui fusionne." >}}

## Pourquoi isoler un agent de code ?

Sans sandbox ni restriction de permissions, un agent lancé sur mon poste dispose des droits de mon utilisateur. Cela peut inclure mes clés SSH, les configurations cloud, des tokens GitHub et les données d'autres projets. S'il a accès au socket d'un Docker rootful, les conséquences peuvent aller bien au-delà.

Claude Code et Codex intègrent leurs propres mécanismes de sandboxing et de gestion des permissions. Mais à force d'être interrompu pour autoriser des commandes, on est vite tenté d'utiliser `--dangerously-skip-permissions` chez Claude Code ou `--yolo` chez Codex. La [documentation de Claude Code](https://code.claude.com/docs/en/permission-modes#skip-all-checks-with-bypasspermissions-mode) recommande de réserver ce mode à un environnement isolé, idéalement sans accès Internet.

Une erreur du modèle suffit à poser problème. Une injection de prompt dans une issue GitHub, une documentation ou une sortie d'outil peut également amener l'agent à exécuter des commandes qui n'ont rien à voir avec la tâche demandée. J'avais abordé ce sujet en septembre dans [Hack the Agent](/posts/hack-the-agent-injection-de-prompt-compromission-systeme/), avec des agents intégrés à une application métier. Le modèle ne constitue pas une frontière de confiance, et nos outils de développement ne font pas exception.

### Conteneur, VM ou sandbox intégrée ?

Il existe plusieurs façons de limiter ce qu'un agent peut faire. Voici un comparatif volontairement simplifié, principalement du point de vue d'un développeur sous Linux :

| Solution | Isolation du noyau | Accès aux fichiers locaux | Réseau |
|---|---|---|---|
| Sandbox intégrée (Claude Code, Codex) | Noyau partagé | Selon le mode et les permissions configurés | Selon l'outil et sa configuration |
| bubblewrap | Noyau partagé | Montages explicitement configurés | À configurer (namespace réseau, proxy, etc.) |
| Conteneur Docker | Noyau partagé | Selon les volumes et les privilèges accordés | À configurer |
| MicroVM Docker Sandboxes | Noyau invité distinct | Projet monté par défaut, montage facultatif | Proxy et règles par destination |
| Agent dans le cloud | Hors du poste local | Code et fichiers transmis au service | Selon le fournisseur |

Un conteneur bien configuré offre déjà une isolation intéressante, mais il partage le noyau de l'hôte. Une microVM ajoute une frontière de virtualisation, sans pour autant éliminer les risques liés à l'hyperviseur et aux intégrations avec l'hôte. Elle permet aussi de donner à l'agent son propre Docker Engine plutôt que de monter `/var/run/docker.sock`, ce qui lui donnerait généralement des droits équivalents à root sur l'hôte avec un Docker rootful.

Il est d'ailleurs possible de cumuler les protections, comme le recommande le [NCSC britannique dans son article sur les risques liés aux agents IA](https://www.ncsc.gov.uk/blogs/managing-the-cyber-risk-of-agentic-ai).

## Docker Sandboxes, fin novembre 2026

### Un produit qui a beaucoup évolué en un an

Docker Sandboxes a beaucoup évolué depuis sa [première version expérimentale](https://www.docker.com/blog/docker-sandboxes-a-new-approach-for-coding-agent-safety/) en novembre 2025 :

- Janvier 2026 : [passage des conteneurs aux microVM](https://www.docker.com/blog/docker-sandboxes-run-claude-code-and-other-coding-agents-unsupervised-but-safely/) sur macOS et Windows.
- Printemps 2026 : arrivée du CLI autonome `sbx` et du support Linux ([v0.21.0 du 31 mars](https://github.com/docker/sbx-releases/releases/tag/v0.21.0)).
- Septembre 2026 : création de VM sans workspace monté ([v0.42.0](https://github.com/docker/sbx-releases/releases/tag/v0.42.0)), fonctionnalité sur laquelle repose mon approche. Docker lance aussi ses [Cloud Sandboxes](https://www.docker.com/blog/introducing-cloud-sandboxes-start-on-your-laptop-finish-in-the-cloud/).

J'utilise la **v0.54.1 du 24 novembre 2026**. Les [release notes](https://docs.docker.com/ai/sandboxes/release-notes/) montrent à quel point le produit évolue vite (changement du CLI et des sorties JSON en v0.48, distribution des agents sous forme de kits en v0.51, etc.). localvm s'appuie notamment sur ces sorties JSON pour vérifier la configuration des VM. Je préfère donc refuser les versions non testées.

### Comment ça fonctionne ?

Docker décrit assez bien les différentes couches d'isolation dans sa [documentation d'architecture](https://docs.docker.com/ai/sandboxes/architecture/) et dans la section [Isolation layers](https://docs.docker.com/ai/sandboxes/security/isolation/).

{{< inline-svg src="images/docker-sandboxes/sbx-isolation.svg" caption="Les couches d'isolation de Docker Sandboxes, simplifiées. En rouge, le montage du projet en lecture-écriture, actif par défaut : j'y reviens juste après." >}}

- Chaque sandbox est une microVM avec un noyau Linux dédié (KVM dans mon cas). L'agent dispose de `sudo` à l'intérieur de la VM.
- Un Docker Engine tourne dans chaque VM. Les images, conteneurs et volumes que crée l'agent ne sont pas ceux de l'hôte.
- Le trafic TCP sortant passe par un proxy sur l'hôte. Les connexions qui ne correspondent à aucune règle d'autorisation sont bloquées. Il existe cependant déjà des destinations autorisées par défaut, notamment pour les agents et leurs dépendances. L'UDP est désactivé par défaut et l'ICMP reste bloqué.
- Pour les services pris en charge par le proxy de credentials, les vrais tokens sont conservés à l'extérieur de la VM. L'agent reçoit une valeur de substitution (sentinelle), que le forward proxy remplace dans les requêtes prévues à cet effet.

L'exécution locale est gratuite, y compris pour un usage professionnel. Les offres de gouvernance centralisée et le cloud sont distincts, tout comme le coût d'utilisation du modèle.

### Ce qui me gêne dans la configuration par défaut

Le fait d'être dans une microVM ne suffit pas à déterminer ce que l'agent peut faire sur l'hôte. Docker propose un certain nombre d'intégrations pour faciliter le développement. Certaines sont plutôt pratiques, mais je préfère ne pas les activer dans le contexte de cet article.

Le **montage du workspace en lecture-écriture** est de loin le point qui me gêne le plus. Supposons que l'agent modifie un `package.json` en y ajoutant un script `postinstall`. Le fichier est déjà sur mon poste. La prochaine fois que je lance un `npm install`, le script peut s'exécuter localement. Même problème avec un `Makefile`, la configuration d'un agent ou certains hooks Git. L'agent n'a pas eu besoin de trouver une faille dans l'hyperviseur pour arriver à ce résultat.

Docker propose un mode `--clone` qui améliore les choses. Le dépôt de l'hôte est monté en lecture seule et l'agent travaille sur son propre clone. Il peut cependant lire le dossier source, y compris les fichiers ignorés par Git, un éventuel `.env` ou la configuration du dépôt.

Il y a aussi le forwarding de l'agent SSH, activé par défaut dans la version que j'ai utilisée. Même sans pouvoir extraire mes clés privées, un processus dans la VM peut demander à mon agent SSH de signer une requête. Les serveurs MCP locaux de type stdio, eux, tournent sur l'hôte. Le partage de skills et certaines intégrations avec le navigateur ou le presse-papiers sont également à prendre en compte.

Enfin, l'allowlist réseau n'est pas une solution de DLP (Data Loss Prevention). Elle limite les destinations, pas les données transmises. Le fournisseur du modèle reçoit nécessairement des informations sur mon projet. Si GitHub est autorisé, une requête authentifiée avec un token fourni par l'agent lui-même peut aussi permettre d'envoyer des données vers un dépôt distant. L'aide de `sbx policy` documente par ailleurs des cas de recouvrement d'adresses IP entre noms d'hôtes autorisés et refusés. Je ne traiterais donc pas ce filtrage comme une séparation absolue entre deux services hébergés sur la même infrastructure.

Voir également la [configuration de sécurité par défaut](https://docs.docker.com/ai/sandboxes/security/defaults/) de sbx.

Ce sont ces points qui m'ont poussé à créer localvm, présenté plus bas. En bref : rien n'est monté en écriture, et le mode par défaut ne transmet qu'un commit, sans fichiers non suivis ni ignorés ([mode snapshot](#mode-snapshot-par-défaut)). Les intégrations avec l'hôte sont désactivées et vérifiées avant chaque commande ([contrôles](#les-contrôles-effectués-par-localvm)). Le travail de l'agent ne revient qu'après une [review](#récupérer-les-modifications--la-review-avant-le-merge) qui signale les [fichiers sensibles](#les-fichiers-de-contrôle). Le filtrage réseau reste en revanche une limite : localvm se contente de le restreindre aux [destinations déclarées pour chaque projet](#adapter-localvm-à-son-projet).

### Un compte Docker, même pour travailler en local

Il faut passer par `sbx login`, y compris si l'on n'utilise aucune sandbox cloud. Docker explique dans sa [FAQ](https://docs.docker.com/ai/sandboxes/faq/) que le compte permet notamment d'identifier l'utilisateur, d'appliquer des politiques et d'authentifier les requêtes vers son infrastructure.

En pratique, cette authentification a eu un impact sur mes tests. Le démon récupère périodiquement des politiques auprès de Docker (`governor: background policy fetch` dans `~/.local/state/sandboxes/sandboxes/sandboxd/daemon.log`), même sur mon installation personnelle. J'ai obtenu deux erreurs de ce type à sept minutes d'intervalle, lors d'un build puis d'une suppression de sandbox :

```text
error: not signed in to Docker
  try: sbx login
   or: sbx daemon restart
```

Lors d'une autre série de tests, deux créations de VM sur cinq ont échoué avec `failed to decrypt secret`. sbx n'arrivait apparemment pas à relire le token stocké sur mon poste KDE. Je n'ai pas identifié la cause exacte, mais relancer la commande a suffi dans les deux cas.

L'exécution des builds se fait localement, mais cela ne veut pas dire que l'outil est indépendant des services de Docker. C'est une dépendance à connaître avant d'adopter sbx pour des workflows plus critiques.

### La télémétrie

D'après la même FAQ, la télémétrie de sbx contient le nom de la commande exécutée, sa durée, son statut (succès ou échec), et le nom du compte Docker s'il est connecté. Docker indique que les prompts et le code ne font pas partie de ces données d'usage.

Cette télémétrie est activée par défaut. Je n'en ai pas l'utilité, j'ai donc préféré la désactiver :

```bash
sbx settings set telemetry.disabled true
sbx daemon restart
export SBX_NO_TELEMETRY=1
```

localvm définit aussi `SBX_NO_TELEMETRY=1` lorsqu'il appelle sbx. Cela ne désactive ni les échanges nécessaires au fonctionnement de sbx, ni la télémétrie éventuelle de Claude Code ou de Codex. Je n'ai pas audité cette dernière. L'envoi de diagnostics est également un réglage distinct (`diagnostics.autoUpload`).

## localvm : le workflow que je cherchais

Mon projet de départ est un orchestrateur de reconnaissance personnel, sous Docker Compose, avec environ 4 000 tests. Mon poste tourne sous Kubuntu 26.04 (KDE/Wayland), avec 14 Gio de RAM. J'utilise Claude Code et Codex via mes abonnements OAuth.

Je voulais que l'agent puisse construire, tester et démarrer l'application dans sa VM, et que je puisse voir le résultat depuis mon navigateur tout en continuant à travailler sur mon dépôt. Le projet [container-use](https://github.com/dagger/container-use) de Dagger propose une approche intéressante avec un conteneur et une branche Git par agent. J'ai repris cette idée avec les microVM de sbx.

**Voici à quoi ressemble aujourd'hui une session avec localvm**, une fois sbx et le projet configurés :

```bash
localvm agent claude
localvm review
git merge localvm/mon-projet-t1
localvm destroy
```

Je lance Claude, je lui confie ma tâche, puis je quitte sa session lorsqu'il a terminé. `review` me montre les changements et me propose de créer une branche Git. Si le résultat me convient, je peux la merger. La dernière commande supprime la VM.

{{< figure src="/images/docker-sandboxes/localvm-demo.gif" alt="Démo en terminal : localvm agent crée une VM où Claude ajoute une route et son test ; localvm review affiche le diff et l'applique sur la branche localvm/my-app-t1 ; git merge l'intègre ; localvm destroy supprime la VM." caption="Le cycle complet sur l'application de démo du dépôt : `agent`, `review`, `git merge`, puis `destroy`." >}}

Il suffit de remplacer `claude` par `codex` pour utiliser l'autre agent. Plusieurs instances d'un même projet peuvent coexister, par exemple `t1` avec Claude et `t2` avec Codex, sans partager leur environnement ni leur Docker Engine.

Le code est disponible sur [GitHub, sous licence MIT](https://github.com/maxime-morel/localvm). C'est principalement du Python (sans dépendance externe) et un peu de Bash. localvm n'est pas un nouvel hyperviseur : il utilise sbx pour l'isolation et ajoute des contrôles sur la manière dont les VM sont créées et utilisées, ainsi que sur les données transférées.

### Deux façons de transmettre le projet à l'agent

{{< inline-svg src="images/docker-sandboxes/localvm-flux.fr.svg" caption="Trait plein : mode snapshot. Pointillés : mode clone." >}}

#### Mode snapshot (par défaut)

Je ne monte aucun dossier de l'hôte dans la VM. Au lieu de cela, localvm exporte un commit Git avec `git archive` et initialise un nouveau dépôt dans la VM, sans historique d'origine ni remote.

L'agent ne voit donc pas mes modifications non commitées, mes autres branches, les fichiers non suivis ni les fichiers ignorés. localvm exclut en plus les chemins susceptibles de contenir des identifiants ou certaines configurations sensibles (`.env*`, `.claude/`, `.codex/`, `.ssh/`, `.aws/`, `.mcp.json`, etc.), même lorsqu'ils sont suivis par Git. Il refuse aussi les liens symboliques, les sous-modules, les fichiers de plus de 16 Mio et les secrets qu'il sait reconnaître. Ce dernier contrôle est une précaution supplémentaire, pas un détecteur exhaustif de secrets. Si le code contient un mot de passe en dur que le détecteur ne reconnaît pas, l'agent pourra le lire.

Par défaut, localvm refuse de préparer une instance si le working tree n'est pas propre. `--committed-only` permet de lui demander explicitement de partir du commit sans les modifications locales.

Au moment de récupérer le travail, un patch est produit à partir d'une base Git temporaire dans la VM, sans réutiliser la configuration Git, les hooks et les filtres que l'agent aurait pu modifier. Sur l'hôte, `apply` utilise un index temporaire et crée un commit sur une nouvelle branche `localvm/<nom>`, à partir du commit initial. Mon working tree, mon index et mon `HEAD` ne sont pas modifiés.

Le principal inconvénient est l'absence d'historique Git. Si j'ai besoin que l'agent analyse des commits précédents ou compare plusieurs branches, ce mode n'est pas adapté.

#### Mode clone

Ce second mode utilise directement le `--clone` de sbx. Le dépôt est monté en lecture seule dans `/run/sandbox/source`, et l'agent travaille dans un clone privé, au même chemin que le projet sur l'hôte. Il dispose de l'historique et peut créer ses propres branches et commits.

Deux particularités méritent d'être mentionnées :

- sbx ajoute un remote `sandbox-<nom>` à mon dépôt. Dans la v0.54.1, ce remote utilise le socket du démon sbx et définit une commande `uploadpack` qui exécute sbx **sur l'hôte** lorsque je fais un fetch. localvm contrôle la configuration de ce remote avant de l'utiliser.
- Le montage source est en lecture seule, mais il est live. L'agent peut lire des fichiers que je crée sur l'hôte après le démarrage de la sandbox. Il a également accès à `.git/config`, qui peut contenir des identifiants dans les URL de remotes. localvm refuse la création lorsqu'il trouve certains noms de fichiers d'identifiants non suivis ou ignorés (`.env*`, `*.pem`, `id_rsa`, etc.). Ce contrôle ponctuel ne résout pas le problème de fond.

Petit détail qui peut prêter à confusion : sur ma version, le résumé de `sbx create` affiche `Workspace: ... (rw)` alors que le montage source est bien en lecture seule.

Je privilégie donc le snapshot lorsque le projet s'y prête. Le mode clone est un compromis pour les cas où l'historique est utile et où je peux maîtriser ce qui est présent dans le dossier.

### Les contrôles effectués par localvm

Avant les opérations dans la VM, localvm vérifie notamment son identité, l'image déclarée, ses montages, ses ressources, son port publié et les autorisations réseau. Il vérifie aussi l'absence de skills partagés et de serveurs MCP statiques. Une instance qui ne correspond plus à sa configuration est refusée, sans fallback vers une exécution locale sur l'hôte.

Les commandes de build et de test s'exécutent dans la VM. localvm vérifie le Docker Engine de la VM, et compare son identifiant à celui de l'hôte lorsque celui-ci est accessible. Ces vérifications s'appuient sur ce que rapporte sbx et ne remplacent pas la sécurité de l'hyperviseur.

Sur une installation de sbx sans sandbox existante, `localvm init-policy` configure une politique réseau globale deny-all et désactive plusieurs intégrations de sbx. Voici les principaux réglages :

| Réglage | Valeur |
|---|---|
| `ssh.agentForwardingEnabled` | `false` |
| `browser.enabled`, `claude.chrome`, `claude.remoteControl` | `false` |
| `clipboard.imagePaste`, `clipboard.textCopy` | `false` |
| `env.rememberHostCommands` | `false` |
| `telemetry.disabled` | `true` |

Attention, il s'agit de réglages globaux de l'installation sbx, pas de réglages propres au projet. Je ne voulais pas qu'un projet ait la possibilité de les modifier pour faciliter son propre build.

## Installer et utiliser localvm

### Les prérequis

Linux avec KVM, Python 3.12+, Bash 4.4+, Git, `flock` et 12 Gio d'espace disque libre. Docker supporte officiellement Ubuntu 24.04 et plus, pas ses dérivées (j'ai néanmoins testé sous Kubuntu 26.04). Docker Engine sur l'hôte est facultatif.

Il faut installer précisément sbx v0.54.1, disponible dans les [releases de sbx](https://github.com/docker/sbx-releases/releases). Le paquet Ubuntu est `docker-sbx` ; pas besoin de Docker Desktop. Voir les [instructions d'installation](https://docs.docker.com/ai/sandboxes/install/).

Après installation de sbx :

```bash
sbx version                     # v0.54.1
sbx login

git clone https://github.com/maxime-morel/localvm ~/src/localvm
~/src/localvm/install.sh        # lien dans ~/.local/bin et complétion Bash
localvm init-policy             # sur une installation sbx sans sandbox

sbx secret set anthropic --oauth  # abonnement Claude
sbx secret set openai --oauth     # abonnement ChatGPT / Codex
```

L'installation de localvm est facultative si vous préférez appeler directement `~/src/localvm/bin/localvm`. Il faut s'authentifier auprès du fournisseur du modèle avant de créer la VM (vous pouvez ne configurer que l'agent que vous comptez utiliser).

### Premier projet

Pour un dépôt existant :

```bash
cd ~/mon-projet
localvm init
localvm doctor
```

Ou, pour essayer l'outil sur une petite API Python dont les tests et le build Docker sont déjà configurés :

```bash
~/src/localvm/examples/init-demo.sh "$HOME/localvm-demo"
cd "$HOME/localvm-demo"
localvm doctor
```

La configuration est enregistrée en dehors du dépôt, dans `~/.config/localvm/projects/`. Elle n'est donc pas transmise à l'agent dans le snapshot et ne peut pas être modifiée par un commit de l'agent.

`doctor` contrôle les prérequis et donne une indication sur ce qu'il faut corriger. Voici un extrait de mon installation :

```text
ok    KVM: /dev/kvm read-write
ok    sbx: sbx version v0.54.1 3df896d5784200e8dfe6dca28ebd7102fe064169
ok    sbx sign-in: signed in
ok    sbx settings: host integrations and telemetry off
ok    network policy: global deny-all, no global allow rule
ok    claude sign-in: anthropic OAuth stored in sbx
ok    codex sign-in: openai OAuth stored in sbx
```

Pour faire un premier essai complet avec la démo, lancez `localvm agent claude`, demandez-lui d'ajouter une route et son test, puis quittez la session :

```bash
localvm test
localvm serve
localvm review
git merge localvm/localvm-demo-t1
localvm destroy
```

`serve` lance l'application dans la VM et affiche son URL sur `127.0.0.1`. Je peux ensuite revenir dans la même session avec `localvm agent` si j'ai d'autres modifications à faire. Si plusieurs instances existent, je précise leur nom, par exemple `localvm agent t2 codex` pour en créer une avec Codex.

### Adapter localvm à son projet

Pour un simple dépôt de code, `localvm init` suffit à créer la configuration. Pour un projet Docker Compose, on peut aussi définir les commandes que l'on souhaite utiliser pour construire, tester et démarrer l'application.

Voici un exemple adapté de la démo :

```json
{
  "version": 1,
  "mode": "snapshot",
  "repo": "/home/max/mon-projet",
  "namespace": "mon-projet",
  "ports": {"guest": 9010, "min": 18500, "max": 18599},
  "resources": {"cpus": 2, "memory": "2g"},
  "agents": {"claude": "docker.io/sbx/claude:latest", "codex": "docker.io/sbx/codex:latest"},
  "network": ["registry-1.docker.io:443", "auth.docker.io:443",
              "production.cloudflare.docker.com:443", "production.cloudfront.docker.com:443",
              "docker-images-prod.6aa30f8b08e16409b46e0173d6de2f56.r2.cloudflarestorage.com:443"],
  "adapter": {
    "kind": "commands",
    "build":  ["docker", "compose", "build"],
    "test":   ["docker", "compose", "run", "--rm", "--build", "-T", "app", "python", "-m", "unittest", "-v"],
    "serve":  ["docker", "compose", "up", "-d", "--build", "--wait", "--wait-timeout", "60"],
    "health": ["python3", "-c", "import urllib.request as u; print(u.build_opener(u.ProxyHandler({})).open('http://127.0.0.1:9010/health', timeout=10).read().decode())"]
  }
}
```

Les quatre principales sections de configuration à adapter sont les suivantes :

- `ports` : le port du service à l'intérieur de la VM, et la plage de ports de l'hôte réservée au projet. `init` attribue un bloc de 100 ports à partir de 18400. Le port effectivement publié reste sur `127.0.0.1`.
- `resources` : CPU et mémoire par VM. Sans limite explicite, sbx peut utiliser tous les CPU et la moitié de la mémoire de la machine, dans ses propres limites. Avec 14 Gio de RAM, je ne vais pas pouvoir lancer plusieurs VM de cette taille ! Pour la démo, 2 CPU et 2 Gio suffisent.
- `network` : les destinations externes nécessaires au projet, chacune sous la forme `hôte:port`. Pour identifier celles qui manquent, je consulte les refus dans `sbx policy log`. C'est notamment ce qui explique le nom assez peu sympathique du CDN de Docker Hub dans la configuration ci-dessus.
- `adapter` : facultatif, avec les commandes `build`, `test`, `serve` et `health`. Ce sont des listes d'arguments exécutées sans shell, à l'intérieur de la VM. localvm communique également ces commandes à l'agent pour qu'il sache comment tester le projet.

Les kits des agents apportent leurs propres autorisations réseau, dont celles pour le fournisseur du modèle, GitHub et certains téléchargements système. La liste `network` de mon projet vient s'y ajouter, elle ne les remplace pas. Les images des kits de l'exemple utilisent `:latest` : le pinning de la version de sbx ne fige donc pas à lui seul tout l'environnement de l'agent.

Une modification de la configuration change son empreinte. Il faut terminer le cycle des instances en cours avant de modifier le fichier, ou utiliser une autre configuration avec son propre namespace.

### Quand le réseau restrictif ne suffit pas

Sur mon orchestrateur de reconnaissance, certaines fonctionnalités nécessitent des connexions à des destinations que je ne connais pas à l'avance. Un accès WHOIS a par exemple échoué avec le profil restrictif.

J'ai ajouté la possibilité d'utiliser un profil réseau `open` dans la configuration du projet :

```json
"network_mode": "open"
```

Pour une nouvelle VM créée avec ce profil, la liste `network` ne limite plus les destinations TCP sortantes. L'ouverture concerne toute la VM, y compris l'agent, et pas seulement l'application que je développe. Il faut être conscient que cela lui offre beaucoup plus de possibilités pour transmettre les données auxquelles il a accès.

Le réseau reste néanmoins celui de sbx, avec son proxy. Pour des outils de reconnaissance qui ont besoin de raw sockets, d'ICMP ou de découvrir le réseau local, je m'orienterais plutôt vers une VM classique.

Il existe également une option `network_udp: true`, qui nécessite d'activer les fonctionnalités expérimentales `platform.allowExperimentalFeatures` et `feature.udp-egress` dans sbx. Je n'ai pas validé l'UDP lors de mes tests. Le WHOIS utilisé passait par TCP.

### Copier des données sans monter de dossier

Un snapshot ne contient que le code exporté. J'ai parfois besoin de fournir au projet des données de test ou de récupérer des résultats produits par l'application, sans pour autant les commiter dans Git.

```bash
localvm copy ./data/resultats vm:data/
localvm copy vm:data/resultats ../exports-vm/
```

La copie nécessite une VM déjà créée et aucune session `agent` ou `shell` en cours. Elle est volontaire : aucun répertoire de l'hôte n'est partagé. localvm vérifie notamment les chemins, refuse les liens, les destinations existantes et certains fichiers sensibles. Le détecteur de secrets est également utilisé à l'envoi. Les limites sont de 1 Gio de contenu et 50 000 entrées par transfert.

Si la destination est dans un dépôt Git sur l'hôte, elle doit être ignorée et non suivie. Les modifications du code doivent revenir par `review` et `apply`. Dans la VM, il faut aussi veiller à ignorer les données qui ne doivent pas figurer dans le patch.

## Récupérer les modifications : la review avant le merge

C'est probablement la partie de localvm qui m'a demandé le plus d'attention. Une bonne isolation pendant la session ne sert pas à grand-chose si je fais ensuite exécuter sur mon poste le premier script modifié par l'agent.

`localvm review` affiche le diff et enregistre son empreinte. En mode snapshot, il s'agit d'un patch par rapport au commit importé. En mode clone, localvm récupère les branches de la VM et montre les nouveaux commits. Seuls les changements commités peuvent revenir dans ce dernier mode. S'il y a plusieurs branches portant de nouveaux commits, `apply --ref BRANCH` permet de choisir celle à intégrer.

`apply` crée une branche à partir du contenu de la dernière review. Il ne fait pas de checkout et ne lance pas de build. Les commandes Git exécutées sur l'hôte désactivent notamment les hooks, les filtres et fsmonitor ; les diffs ne font pas appel aux programmes de diff externes ni aux textconv. J'y reviendrai, car une de ces précautions est issue d'un bug assez intéressant découvert pendant les tests.

Le contenu a tout de même été écrit par un agent et doit être considéré comme non fiable. Je peux faire une review parfaitement légitime, puis passer à côté d'un comportement malveillant dans un fichier Python. Je souhaitais au minimum que certains types de modifications soient particulièrement visibles lors de la review.

### Les fichiers de contrôle

Je parle ici des fichiers qui peuvent modifier le comportement du prochain build, du prochain agent ou d'une action Git sur mon poste. Quelques exemples :

| Famille | Exemples |
|---|---|
| Instructions et configuration IA | `AGENTS.md`, `CLAUDE.md`, `.claude/`, `.codex/`, `.cursor/`, `.mcp.json` |
| Git et hooks | `.gitattributes`, `.gitignore`, `.gitmodules`, `.githooks/`, `.husky/`, `.pre-commit-config.yaml` |
| CI/CD | `.github/`, `.gitlab/`, `.gitlab-ci.yml`, `.circleci/` |
| Docker | `Dockerfile*`, `compose.*`, `docker-compose.*`, `.devcontainer/` |
| Dépendances | `package.json`, `.npmrc`, `pyproject.toml`, `setup.py`, `Cargo.toml`, `Gemfile`, `composer.json` |
| Build et tests | `Makefile`, `justfile`, `Taskfile.yml`, `CMakeLists.txt`, `conftest.py`, `*.config.js`, `*.config.ts` |
| Environnement et modes de fichier | `.envrc`, `.tool-versions`, liens symboliques, sous-modules et fichiers exécutables modifiés ou ajoutés |

La [liste complète des fichiers de contrôle](https://github.com/maxime-morel/localvm/blob/main/docs/control-files.md) est dans le dépôt. localvm les signale dans le diff et refuse de les appliquer sans confirmation explicite. Il faut taper `yes` dans un terminal, ou utiliser `--allow-control-files`.

Une liste générique ne pourra jamais couvrir tous les projets. Si mon `Makefile` appelle un script situé dans `scripts/`, je veux probablement être averti lorsque l'agent modifie ce script, même si le `Makefile` ne change pas. Je peux donc étendre la liste dans la configuration du projet :

```json
"review": {"control_paths": ["Procfile", "scripts/"]}
```

Un nom sans `/` est reconnu à toute profondeur ; un chemin terminé par `/` désigne un dossier à partir de la racine du dépôt. Ce paramètre ajoute des contrôles et ne retire pas ceux déjà présents.

Je n'ai pas voulu faire un scanner de code malveillant. Un fichier ordinaire peut contenir du code qui sera exécuté par un test, un import ou le lancement de l'application. Il faut lire le diff dans son ensemble, pas seulement les fichiers signalés. localvm affiche d'ailleurs systématiquement cet avertissement lorsqu'il y a des changements :

```text
UNTRUSTED CHANGES: read every line before localvm apply.
```

Je fais ensuite le merge moi-même. Il reste bien sûr possible que celui-ci déclenche un hook ou qu'un outil de l'hôte réagisse aux nouveaux fichiers, selon la configuration locale. Les protections de localvm ne s'étendent pas aux commandes Git que je lance moi-même.

### Supprimer l'environnement de travail

La VM n'est pas recréée à chaque ouverture de l'agent. Elle conserve ses fichiers, images Docker et dépendances jusqu'à sa suppression. On peut donc reprendre une tâche interrompue sans tout reconstruire.

`destroy` vérifie le contenu actuel de la VM avant de la supprimer, quitte à la redémarrer. S'il n'y a aucun changement de code, une review n'est pas nécessaire. Sinon, les changements doivent correspondre à la dernière review. Si je n'ai pas appliqué cette review, le patch ou les refs Git récupérées sont conservés sur l'hôte. En mode clone, un changement non commité ou un HEAD qui ne correspond à aucune pointe de branche récupérée bloque la suppression.

Après un merge, la branche temporaire est nettoyée si elle est contenue dans une autre branche locale et qu'aucun worktree ne l'utilise. Les références non intégrées sont conservées. Attention en revanche aux résultats ignorés par Git, aux volumes et aux images Docker : ils disparaissent avec la VM. Il faut exporter ce dont on a besoin avant de confirmer `destroy`.

## Ce que donnent les tests en pratique

J'ai fait une première série de tests le 29 novembre sur mon orchestrateur, puis une seconde le 30 novembre sur des dépôts de démo neufs. Cette dernière m'a notamment permis de valider Claude Code et Codex dans les deux modes, avec une installation de localvm indépendante de mon projet d'origine.

J'ai utilisé une seule VM à la fois, avec 2 CPU et 2 Gio de RAM. Voici quelques mesures relevées sur les petits projets de démo, hors échecs de création de VM :

| Opération | Temps observé |
|---|---|
| Création de la VM, import du dépôt et vérification du Docker Engine | 37 à 62 s |
| `agent-smoke` (réponse attendue du modèle, avec Codex) | 14 s |
| Ajout d'une route et de son test par l'agent, exécution des tests comprise | 12 à 86 s |
| `localvm test` (build compris) | 31 à 41 s |
| `localvm serve` (jusqu'à ce que le service réponde) | 43 s |
| `localvm review` | 5 à 22 s |
| `localvm destroy` | 6 à 27 s |

Ces mesures donnent un ordre de grandeur, pas un benchmark. Les tâches étaient simples ; les durées dépendent notamment des téléchargements et des builds. Pour mon usage, attendre environ une minute à la création d'une VM est tout à fait acceptable.

### Les accès depuis la VM

Lors des premiers tests, j'ai vérifié plusieurs points depuis la sandbox :

| Vérification | Résultat |
|---|---|
| Accès à mon dossier personnel | Absent de la VM ; `/home` ne contient que `agent` et `_apt` |
| Docker Engine | Identifiant différent de celui du moteur sur l'hôte |
| Accès au registry Docker Hub | HTTP 401, donc accessible mais authentification nécessaire |
| Accès à `example.com` et PyPI (non autorisés) | HTTP 403 du proxy |
| Accès à mon instance Ollama sur l'hôte | HTTP 403 |
| Contenu de `OPENAI_API_KEY` | Sentinelle de 13 caractères |

J'ai aussi trouvé un `GH_TOKEN` de la forme `gho_sbx...`, alors que je n'avais enregistré aucun secret GitHub. Il s'agissait là encore d'une sentinelle fournie par le kit, pas d'un token que j'aurais laissé traîner sur le poste.

Ces vérifications sont cohérentes avec l'architecture décrite par Docker. Il ne s'agit cependant pas d'un audit de sécurité de sbx ni de son hyperviseur. Je n'ai pas cherché de vulnérabilité dans l'implémentation du proxy ou dans le mécanisme de virtualisation.

### Claude Code et Codex à l'usage

Les deux agents ont réalisé les tâches que je leur ai confiées sans me demander de permission pour les commandes. Dans le cas de Claude Code, le `--dangerously-skip-permissions` est ajouté par le kit Docker lui-même, ce que l'on peut vérifier avec `sbx kit inspect`. localvm n'a pas besoin de lui ajouter ce flag.

J'ai notamment demandé à un agent de modifier `AGENTS.md`. Après la review, j'ai tenté d'appliquer les changements sans autoriser les fichiers de contrôle :

```text
refused: the reviewed changes touch control files:
  "AGENTS.md"
read them again, then pass --allow-control-files
```

Dans un terminal, localvm demande de taper `yes` pour poursuivre. Après une application réussie, seule la branche temporaire apparaît sur l'hôte. Ni mon working tree, ni mon index, ni le commit sur lequel je travaillais n'ont bougé.

En mode clone, Codex a pris l'initiative de créer une branche `add-health-details` plutôt que de commiter sur `main`. Ce cas était prévu : localvm a retrouvé les nouveaux commits au moment du fetch et a pu créer sa branche à partir de ce travail.

Sur mon orchestrateur, j'ai vérifié depuis mon navigateur une modification de l'interface. Au début, je voyais encore les anciennes couleurs : le code avait changé, mais pas l'image Docker. Après un rebuild dans la VM, le résultat était bien visible et j'ai pu récupérer la modification sur une branche.

J'ai également testé la copie dans les deux sens (dont un fichier de 33 Mio avec le même SHA-256 au retour), le refus d'écraser une destination existante et la suppression d'une VM arrêtée sans changement de code. Le profil `open` a permis une résolution DNS et une connexion TCP externe.

### Simulation d'un agent malveillant

Lors de la première série de tests, j'ai simulé un agent malveillant en introduisant deux modifications dans le projet : un hook `SessionStart` dans `.claude/settings.json` et une instruction `RUN` supplémentaire dans le `Dockerfile`. J'ai également fait exécuter un `git gc` dans la VM pour vérifier que la récupération des changements ne dépendait pas d'une structure particulière de la base Git de l'agent.

Le hook m'intéressait particulièrement. Avec le workspace monté en lecture-écriture, un hook de ce type pourrait se déclencher à ma prochaine ouverture de Claude Code sur l'hôte, selon les permissions et la configuration de l'outil. La seconde modification pourrait s'exécuter lors du prochain build de l'image.

La première version de mon outil a refusé de supprimer la VM sans export récent. La review a ensuite identifié les deux fichiers, malgré le `git gc` :

```text
Control or input-excluded paths (remaining paths are also untrusted):
  ".claude/settings.json"
  "Dockerfile"
```

À ce stade, ils n'étaient encore que dans la VM et dans le patch récupéré, et non dans mon dossier de travail. La première version de l'outil ne faisait qu'afficher cet avertissement. J'ai depuis ajouté la confirmation obligatoire au moment de l'`apply`.

C'est le scénario qui, à mon sens, illustre le mieux l'intérêt du workflow. La microVM limite les possibilités de l'agent pendant la session. Le fait de ne pas monter le workspace en écriture me laisse ensuite une occasion de repérer une modification dangereuse avant qu'elle ne soit utilisée sur l'hôte.

## Quelques problèmes intéressants rencontrés pendant le développement

### `git archive` lançait des programmes sur mon poste

Git permet de déclarer des *filtres* : des commandes qu'il lance lui-même pour transformer certains fichiers quand il les lit ou les écrit. Git LFS fonctionne de cette façon. Un filtre est défini dans la configuration du dépôt, puis associé à des fichiers par `.gitattributes`.

J'avais écrit un test pour vérifier qu'`apply` n'exécutait aucun de ces filtres. Le test a échoué, mais pas là où je l'attendais : le marqueur écrit par le filtre de test existait déjà dès la préparation du snapshot, avant même `apply`.

J'étais parti du principe que `git archive` se contentait de lire les objets Git, sans rien exécuter. C'était même écrit dans la documentation de ma fonction. En réalité, `git archive` applique les filtres déclarés aux fichiers qu'il exporte, comme le ferait un checkout. Utiliser une commande Git bas niveau (*plumbing*) ou une commande qui ne fait pas de checkout ne suffit donc pas à écarter ce comportement. Autrement dit, localvm pouvait lancer un programme sur l'hôte à chaque préparation, ce qu'il promettait justement d'éviter.

J'ai donc repris tous les appels à Git sur l'hôte pour neutraliser les filtres déclarés, en plus des hooks et des autres mécanismes déjà désactivés. Cela ne dispense pas de faire confiance au dépôt de départ et à son contenu. Mais je ne voulais pas que la préparation ou la récupération du travail soit une occasion supplémentaire d'exécuter un programme via Git.

### `git gc` et des changements que je perdais à l'export

Le `git gc` avait initialement fait échouer l'export, qui ne reconnaissait pas certains fichiers de la base Git réorganisée. Une première correction paraissait suffisante, jusqu'à un test avec un `git add` suivi d'un remplacement du contenu avant le commit : Git avait rangé les objets abandonnés dans un cruft pack, accompagné d'un fichier `.mtimes` que l'export refusait encore. Ce cas est maintenant pris en compte.

Autre cas : si un fichier suivi par Git figurait également dans `.gitignore`, ses modifications disparaissaient du patch en mode snapshot, sans erreur. La review du code m'a permis de repérer ce problème, puis de le reproduire et de le corriger.

Récupérer le travail de l'agent est finalement plus compliqué que créer sa VM !

### Une autorisation réseau que je n'avais pas prévue

Lors du premier essai sur un dépôt de démo, localvm a refusé de poursuivre après la création de la VM avec `unexpected VM network grant`.

Les kits Claude et Codex ajoutent eux-mêmes une autorisation vers `deb.debian.org:80`. Cette destination figurait déjà dans la liste de mon projet d'origine. Je n'avais donc jamais vu cette différence entre les permissions attendues et celles effectivement appliquées. Sur un dépôt de démo avec une configuration plus réduite, le problème est immédiatement apparu.

Je préfère ce type d'échec à un outil qui accepterait silencieusement une règle réseau supplémentaire. La vérification tient maintenant compte de cette autorisation des kits.

### L'environnement de test et les problèmes d'authentification

Quelques autres points à connaître si vous faites vos propres essais :

- Le premier diagnostic de KVM m'indiquait que `/dev/kvm` était absent. En réalité, le programme qui lançait le diagnostic était lui-même confiné et ne voyait pas le périphérique. Il était bien accessible depuis mon poste.
- La mise à niveau d'Ubuntu avait désactivé le dépôt apt de Docker. J'ai dû le réactiver (avec `REPO_ONLY=1` et le script `get.docker.com`) pour installer le paquet `docker-sbx`, sans réinstaller mon Docker Engine ni ajouter Docker Desktop.
- Une VM Codex créée avant la connexion OAuth restait configurée en mode clé d'API et obtenait des 401, même après la connexion. localvm exige maintenant l'authentification avant de créer la VM.
- Les échecs de création liés à `failed to decrypt secret` m'ont amené à revoir la reprise après erreur. Une nouvelle tentative est possible si sbx n'a laissé ni VM ni remote. En cas d'interruption ou de timeout avec un état incertain, une vérification manuelle reste nécessaire.
- Codex a également atteint son quota d'utilisation lors de la première série de tests. Le smoke test a échoué, et j'ai poursuivi avec Claude. Codex a fonctionné lors de la série suivante.

J'ai aussi corrigé deux problèmes propres à ma démo Docker Compose : un `docker compose run` pouvait tester une ancienne image (d'où le `--build` dans l'adapter), et le service ne redémarrait pas après un arrêt de la VM, faute de `restart: unless-stopped`.

## Ce que localvm ne fait pas (encore)

localvm en est à sa première version publique : environ 650 lignes de Bash, 3 000 lignes de Python et 193 tests automatisés, qui passent sans vrai sbx. Il couvre mon usage, c'est-à-dire un poste Linux, Claude Code ou Codex, et un projet construit avec Docker Compose. En dehors de ce cadre, il faudra l'adapter.

**Plateforme et versions**

- **Linux avec KVM uniquement.** sbx existe aussi sur macOS et Windows, mais localvm n'y a pas été testé.
- **sbx v0.54.1 exactement.** Les options et les sorties JSON de sbx changent d'une version à l'autre. Chaque nouvelle version devra être revérifiée avant que localvm l'accepte.
- **Des kits d'agents qui évoluent à leur propre rythme.** Docker publie les kits Claude et Codex séparément de sbx. La configuration du projet permet de les figer par empreinte (`@sha256:…`) plutôt que d'utiliser `:latest`.

**Agents et projets**

- **Claude Code et Codex uniquement**, connectés par abonnement (OAuth), sans clé d'API.
- **Une instance reste liée à son agent.** Pour reprendre avec Codex une tâche commencée avec Claude, par exemple après avoir épuisé son quota, il faut aujourd'hui appliquer la branche, puis créer une nouvelle instance à partir de celle-ci.
- **Un seul port publié**, sans GPU, sans accès aux services de l'hôte (base de données locale, Ollama) ni serveur MCP local.
- **En mode snapshot**, pas de lien symbolique, de sous-module ni de fichier de plus de 16 Mio, ce qui écarte une partie des monorepos JavaScript.

**Ce que l'isolation ne règle pas**

- **Un token masqué reste utilisable.** L'agent ne peut pas lire sa valeur, mais il peut s'en servir pour toutes les requêtes autorisées.
- **Les destinations autorisées reçoivent des données.** Le fournisseur du modèle voit le code, et toute autre destination autorisée peut servir de sortie.
- **sbx reste le point de confiance.** localvm vérifie ce que sbx rapporte. Il ne peut pas détecter une VM ou un hyperviseur compromis.

La prochaine évolution que j'envisage concerne le changement d'agent : passer une tâche de Claude à Codex en une seule commande, sans perdre le travail en cours ni contourner la review.

## Ce que je retiens de Docker Sandboxes

Docker Sandboxes est probablement la solution la plus proche de ce que je cherchais sous Linux. Comme chaque VM a son propre Docker Engine, l'agent peut construire et lancer toute l'application avec Docker Compose sans jamais toucher au Docker de mon poste. Avec un simple conteneur, il aurait fallu lui monter le socket Docker de l'hôte, ce qui revient à lui confier la machine. Et grâce au port publié, je vois le résultat dans mon navigateur pendant qu'il travaille.

Je ne conserverais en revanche pas le montage en lecture-écriture pour un agent que je laisse travailler en autonomie. À titre personnel, je préfère prendre quelques minutes pour relire un diff à la fin d'une tâche plutôt que valider des dizaines de commandes shell au cours de la session. Avec localvm, je peux le faire sans que l'agent ait déjà modifié mon environnement de travail.

Je reste responsable de ce que je merge. Un agent qui modifie l'application peut aussi modifier les tests censés la valider. Un build réussi et des tests au vert ne sont pas une raison pour faire l'impasse sur la review.

Vous pouvez retrouver localvm sur [github.com/maxime-morel/localvm](https://github.com/maxime-morel/localvm), avec la documentation, un projet de démo et les tests, sous licence MIT. Si vous travaillez avec un setup similaire sous Linux, vos retours m'intéressent, notamment sur les contraintes réseau et les types de fichiers que vous souhaiteriez protéger dans vos propres projets.

Je reviendrai dans un prochain article sur ma présentation à la French Tech Mauritius, avec un angle plus large sur la sécurité du vibe coding et les différentes options pour isoler les agents de développement.
