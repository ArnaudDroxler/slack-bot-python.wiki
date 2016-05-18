# But
Implémenter le jeu du [cadavre exquis](https://fr.wikipedia.org/wiki/Cadavre_exquis_(jeu)) à l'aide d'un bot Slack.

# Fonctionnement
1. Un joueur "admin" veux lancer une partie, il en informe le bot
2. Pour configurer la partie, le bot demande à l'admin :
 * une liste de joueurs
 * le nombre de tour par joueur
 * le nombre de mots apparents à chaque tour*
 * (le temps de timeout, au bout duquel le bot passe le tour d'un joueur s'il ne participe pas)
3. Le bot contacte chaque joueurs pour les informer qu'ils sont dans le jeu
4. 