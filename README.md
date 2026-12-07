# TP7 Spring AI : Microservices « Calculatrice » agentiques (MCP + Groq)

Architecture MicroServices, MPSRCC1, FSS. Étudiant(e) : [Fatma Cherif]. Suite des TP5 et TP6.

## Description
`calcul-service` et `historique-service` sont des serveurs MCP (`POST /mcp`, outils `@McpTool`), en plus de leur
API REST et du gRPC du TP6. Le microservice `assistant-service` (port 8090) est un agent Spring AI : il envoie la
question en français à un LLM hébergé par Groq (`openai/gpt-oss-120b`). Le LLM choisit l'un des 7 outils MCP,
Spring AI l'exécute, puis le LLM rédige la réponse.
Pour enregistrer une opération, `historique-service` demande le résultat à `calcul-service` en gRPC
(instance trouvée dans Eureka). L'agent est inscrit dans Eureka, configuré par `config-service` et routé par la
passerelle. Le LLM ne calcule jamais : les calculs et l'historique restent dans les microservices.

## Modules et ports
| Module | Port | Rôle |
|---|---|---|
| eureka-service | 8761 | Annuaire |
| config-service | 9999 | Serveur de configuration (dépôt Git `calculatrice-config-repo`) |
| calcul-service | 8081 / 9091 et 8083 / 9093 | REST + gRPC + MCP (somme, soustraction, produit, division) |
| historique-service | 8082 | REST + MCP (enregistrerOperation, listerOperations, lireOperation), client gRPC |
| assistant-service | 8090 | Agent IA : `GET /chat`, `GET /outils` |
| gateway-service | 8888 | Passerelle (routes dynamiques) |

## Lancement
1. Définir la variable d'environnement `GROQ_API_KEY` (clé personnelle créée sur console.groq.com).
   Elle n'est écrite dans aucun fichier du projet.
2. Placer `calculatrice-config-repo` (avec son dossier `.git`) et adapter `spring.cloud.config.server.git.uri`
   dans `config-service/src/main/resources/application.properties` (ou variable `CONFIG_REPO_URI`).
3. Ouvrir `calculatrice-spring-cloud/pom.xml` dans IntelliJ (JDK 21), puis lancer `mvn clean compile` sur
   `calcul-service` et `historique-service` (génération du code gRPC à partir de `calcul.proto`).
4. Lancer dans l'ordre : eureka-service, config-service, calcul-service (8081), calcul-service
   (`--server.port=8083 --spring.grpc.server.port=9093`), historique-service, assistant-service, gateway-service.

## Tests réalisés (Swagger UI de l'assistant : http://localhost:8090/swagger-ui.html)
| N° | Requête | Résultat attendu | Trace observée dans les consoles |
|---|---|---|---|
| 0 | `GET /outils` | 7 outils | assistant : connexion aux 2 serveurs MCP |
| 1 | Bonjour, que sais-tu faire ? | présentation, aucun outil | aucune |
| 2 | Combien font 8 plus 2 ? | 10 | calcul-service : `MCP somme 8+2` |
| 3 | Multiplie 6 par 7 | 42 | calcul-service : `MCP produit 6*7` |
| 4 | Divise 7 par 0 | erreur expliquée (division par 0 impossible) | calcul-service : `MCP division 7/0` |
| 5 | Enregistre dans l'historique la somme de 8 et 2 | opération n° 1 enregistrée (10) | historique : `MCP enregistrerOperation`, puis `gRPC ->`, puis trace gRPC dans calcul-service |
| 6 | Enregistre aussi le produit de 6 par 7, puis la division de 7 par 2 | opérations n° 2 (42) et n° 3 (3.5) | deux appels d'outil successifs |
| 7 | Enregistre la racine de 9 | échec : opérateur inconnu | historique seulement, rien dans calcul-service |
| 8 | Quelles opérations ai-je enregistrées ? | opérations 1, 2 et 3 | historique : `MCP listerOperations` |
| 9 | Et maintenant, multiplie le résultat de la première par 3 | 30 (la mémoire fournit le 10) | calcul-service : `MCP produit 10*3` |
| 10 | Quelle est la capitale de la Tunisie ? | `JE NE SAIS PAS` | aucun outil |

Contrôles complémentaires :
- `GET http://localhost:8082/operations` liste les opérations créées par l'agent (même `OperationService`).
- La question 9 avec `conversation=autre` ne retrouve pas le 10 : la mémoire est liée à l'identifiant de conversation.
- Via la passerelle (`http://localhost:8888/assistant-service/chat?question=...`), la réponse est identique.

## Captures d'écran
**1. Annuaire Eureka : CALCUL-SERVICE (2 instances), CONFIG-SERVICE, HISTORIQUE-SERVICE, ASSISTANT-SERVICE, GATEWAY-SERVICE**

![eureka](captures/01-eureka.png)

**2. Outils MCP découverts par l'agent (`GET /outils` : les 7 outils)**

![outils](captures/02-outils.png)

**3. Dialogue : enregistrement d'une opération (test 5) et liste de l'historique (test 8)**

![dialogue](captures/03-dialogue.png)

**4. Consoles : `MCP enregistrerOperation` (historique), `gRPC ->` puis trace gRPC et `MCP somme` (calcul-service)**

![consoles](captures/04-consoles.png)

**5. Agent atteint à travers la passerelle (port 8888)**

![passerelle](captures/05-passerelle.png)

## git log --oneline du dépôt de configuration
```
(coller ici la sortie de la commande git log --oneline)
```

## Réponses aux questions
(coller ici vos réponses aux parties A à F et aux questions de synthèse du sujet)
