# TP7 Spring AI : Microservices « Calculatrice » agentiques (MCP + Groq)

Architecture MicroServices, MPSRCC1, FSS. Étudiant(e) : [Prénom Nom]. Suite des TP5 et TP6.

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

**4. Consoles : traces `MCP somme`, `MCP produit`, `MCP division` (calcul-service) et `MCP enregistrerOperation` (historique-service)**

![consoles](captures/04-consoles.png)

**5. Mémoire (test 9) et hors sujet (test 10)**

![memoire](captures/05-memoire-horssujet.png)

## Réponses aux questions
(coller ici vos réponses aux parties A à F et aux questions de synthèse du sujet)
