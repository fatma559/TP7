# TP7 Spring AI : Microservices « Calculatrice » agentiques (MCP + Groq)

Architecture MicroServices, MPSRCC1, FSS. Étudiant(e) : Fatma Cherif. Suite des TP5 et TP6.

## Description
`calcul-service` et `historique-service` sont des serveurs MCP (`POST /mcp`, outils `@McpTool`), en plus de leur
API REST et du gRPC du TP6. Le microservice `assistant-service` (port 8090) est un agent Spring AI : il envoie la
question en français à un LLM hébergé par Groq (`openai/gpt-oss-120b`). Le LLM choisit l'un des 7 outils MCP,
Spring AI l'exécute, puis le LLM rédige la réponse. Le LLM ne calcule jamais : les calculs et l'historique
restent dans les microservices. L'agent est inscrit dans Eureka et routé par la passerelle.

## Modules et ports
| Module | Port | Rôle |
|---|---|---|
| eureka-service | 8761 | Annuaire |
| config-service | 9999 | Serveur de configuration |
| calcul-service | 8081 / 9091 et 8083 / 9093 | REST + gRPC + MCP |
| historique-service | 8082 | REST + MCP, client gRPC |
| assistant-service | 8090 | Agent IA : `GET /chat`, `GET /outils` |
| gateway-service | 8888 | Passerelle |

## Lancement
1. Variable d'environnement `GROQ_API_KEY` (clé personnelle, jamais écrite dans un fichier).
2. Générer le code gRPC : `clean` puis `compile` sur `calcul-service` et `historique-service`.
3. Lancer dans l'ordre : eureka-service, calcul-service (8081), calcul-service
   (`--server.port=8083 --spring.grpc.server.port=9093`), historique-service, assistant-service, gateway-service.

## Tests réalisés (Swagger UI de l'assistant : http://localhost:8090/swagger-ui.html)
| N° | Question (`GET /chat`) | Résultat obtenu | Trace observée |
|---|---|---|---|
| 1 | Bonjour, que sais-tu faire ? | Présentation des capacités, sans outil | aucune trace dans calcul ni historique |
| 2 | Combien font 8 plus 2 ? | 10 | calcul-service : `MCP somme 8+2` |
| 3 | Multiplie 6 par 7 | 42 | calcul-service : `MCP produit 6*7` |
| 4 | Divise 7 par 0 | Erreur expliquée : division par 0 impossible | calcul-service : `MCP division 7/0` |
| 7 | Enregistre la racine de 9 | Échec : opérateur inconnu | historique-service : `MCP enregistrerOperation racine 9`, rien dans calcul-service |
| 9 | Et maintenant, multiplie le résultat de la première par 3 | 30 (la mémoire fournit le 10) | calcul-service : `MCP produit 10*3` |
| 10 | Quelle est la capitale de la Tunisie ? | `JE NE SAIS PAS` | aucun outil appelé (consigne du prompt système) |

Observations :
- Le LLM n'effectue jamais le calcul lui-même : chaque résultat vient de `calcul-service` (tests 2, 3, 4, 9).
- Le test 7 montre que l'agent atteint aussi `historique-service` par MCP et que l'erreur est expliquée sans être inventée.
- Le test 9 montre la mémoire de conversation : la réponse précédente est retrouvée grâce à l'identifiant de conversation.
- Le test 10 montre que le prompt système cadre le comportement de l'agent.

## Captures d'écran
**1. Annuaire Eureka : les services enregistrés (CALCUL-SERVICE avec 2 instances, HISTORIQUE-SERVICE, ASSISTANT-SERVICE)**

![eureka](captures/01-eureka.png)

**2. Outils MCP découverts par l'agent (`GET /outils` : les 7 outils)**

![outils](captures/02-outils.png)

**3. Dialogue avec l'agent : tests 2, 3 et 4 (calculs et erreur)**

![dialogue](captures/03-dialogue.png)


**4. Mémoire (test 9) et hors sujet (test 10)**

![memoire](captures/05-memoire-horssujet.png)

## Réponses aux questions
## Historique du dépôt de configuration (`calculatrice-config-repo.zip`)
```
e4635eb Groq : exclure le raisonnement des reponses
c3d69b9 Configuration d'assistant-service
121ccab Serveur MCP d'historique-service
e042377 Serveur MCP de calcul-service
6e9e92d Port gRPC de calcul-service publie dans Eureka
849ea9e TP6 : historique-service remis a ses valeurs par defaut
5d12e91 Limite d'historique-service abaissee a 2, nom d'equipe modifie
9e656dd Limite de calcul-service relevee a 2000
973f24a Configuration initiale de la calculatrice
```

## Réponses aux questions

**A. Conception**
1. Description vide ou trompeuse : le LLM choisit le mauvais outil ou n'appelle pas le bon (il ne voit que nom + description).
2. Il ne calcule pas lui-même : fiabilité (il peut se tromper) et rôle des microservices (source de vérité, limite des opérandes, traces).
3. Les clients REST et gRPC ne sont pas affectés : MCP est un point d'entrée de plus sur la même `Calculatrice`.
4. `historique-service` enregistre, avec `CalculGrpcClient` (TP6). Sans Groq, plus d'interface en langage naturel.
5. Dans le dépôt Git : nom et URL des serveurs MCP, modèle, `base-url` Groq, température. Jamais la clé d'API (dépôt lisible par tous) : variable d'environnement `GROQ_API_KEY`.

**B. calcul-service serveur MCP**
- B.1 : même délégation à `Calculatrice` ; seuls changent le protocole, le format des erreurs et le client. `@McpTool` n'est pas mis sur le contrôleur (lié à HTTP).
- B.2 : un message en clair permet au LLM d'expliquer l'erreur ; `-1` ou `0` serait pris pour un résultat valide.
- B.3 : la limite relue dans l'`Environment` s'applique en REST, gRPC et MCP après un refresh ; pour ne l'écrire qu'une fois, la mettre dans `Calculatrice`.

**C. historique-service**
- C.1 : « vérifier + calculer + ajouter » est commun ; on le déplace dans `OperationService`.
- C.2 : le résultat enregistré doit venir de `calcul-service`, pas d'une recopie faite par le LLM.

**D. Agent**
- D.1 : Swagger → passerelle → assistant-service → Groq (HTTPS) → `tools/call` MCP vers historique-service → Eureka (`grpc.port`) → gRPC vers calcul-service → réponse → Groq → Swagger. La question 6 demande 3 aller-retours vers Groq.
- D.2 : MCP toujours sur 8081 (URL en dur) ; gRPC en alternance 8081/8083 (Eureka, tour de rôle).
- D.3 : autre conversation = mémoire vide ; pour persister, un `ChatMemoryRepository` JDBC.
- D.4 : sans la consigne, le modèle peut répondre sans appeler l'outil.

**E. Ce que voit le LLM**
- E.1 : 2 requêtes vers Groq pour la question 2, 1 pour « Bonjour ».
- E.2 : avec des centaines d'outils, le prompt devient énorme (coût, latence, mauvais choix).

**F. Passerelle**
- F.1 : la passerelle joue le rôle de LoadBalancer pour MCP.
- F.2 : *sticky sessions* ; inconvénient : charge mal répartie, session perdue si l'instance tombe.
- F.3 : un refresh ne change que ce qui est relu dynamiquement (`@RefreshScope`, `@ConfigurationProperties`, niveau de log) ; serveur MCP, connexions et STATELESS demandent un redémarrage.

**Synthèse**
1. Tableau A.3 : Client → D.8 ; Programmes → D.7 ; Dépendances → B.1, C.1, D.2 ; Configuration → B.3, C.3, D.4 ; Méthode appelable → B.2, C.2 ; Découverte → `GET /outils` ; Qui décide → D.8, D.4 ; Mémoire → test 9 ; Erreurs → tests 4 et 7 ; Dépendance externe → D.1.
2. Trajet : Swagger → (HTTP) passerelle → Eureka → assistant-service → (HTTPS) Groq → (MCP) historique-service → Eureka (`grpc.port`) → (gRPC) calcul-service → retour jusqu'à Swagger.
3. REST : Swagger, annotations MVC, adresse saisie. OpenFeign : historique-service, `@FeignClient`, nom via Eureka. gRPC : historique-service, `calcul.proto`, `DiscoveryClient` + `grpc.port`. MCP : l'agent, schéma des outils, URL fixe ou passerelle.
4. Communs : Spring Boot/Web, client Eureka/Config, Actuator, Swagger, route dynamique. Différences : Spring AI + client MCP, ni gRPC ni Feign, aucune logique métier, clé en variable d'environnement, mémoire en RAM. Deux instances : mémoire non partagée, il faut un repository JDBC.
5. Prompt vague → le modèle calcule seul ; description trompeuse → mauvais outil ; température haute → arguments inventés.
6. Impossible : résultat faux ou limite contournée (fait par les microservices). Possible : mauvaise interprétation, outil non appelé, appel mal formé, reformulation fausse.
7. L'agent parle MCP aux deux services ; historique appelle calcul en gRPC (adresse via Eureka). Quatre protocoles : HTTP, HTTPS, MCP, gRPC.
8. Clé sur GitHub : vol/abus de quota, et elle reste dans l'historique Git. En production : `{cipher}` ou Vault. Pas dans le dépôt de config car lisible par tous.
9. Un nouveau canal appelle la même méthode de l'agent ; il suffit d'un adaptateur.
10. `mvn clean package -DskipTests`, puis `java -jar` de chaque module dans l'ordre (eureka, config, calcul 8081, calcul 8083 avec `--server.port=8083 --spring.grpc.server.port=9093`, historique, assistant avec `set GROQ_API_KEY=...`, gateway).
11. Dépôt : propriétés `spring.ai.mcp.server.*` et `spring.ai.openai.base-url/model/temperature` + URL MCP : redémarrage ; `logging.level.org.springframework.ai` : refresh ; `spring.ai.openai.api-key` : jamais dans le dépôt.
