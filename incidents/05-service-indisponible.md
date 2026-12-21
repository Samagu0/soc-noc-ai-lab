# Incident n°5 — Service indisponible et alertes de disponibilité

Scénario simulé, données fictives. Exercice du lab SOC/NOC piloté par IA, réalisé le 21 décembre 2026.

## Situation

Lundi 8 h 47, la boutique en ligne fictive de Maya23 ne répond plus. Trois alertes presque en même temps :

- le site `boutique.maya23.example` est muet depuis 8 h 42, soit 5 minutes ;
- le serveur répond au ping, mais son processeur est à 98 % depuis 8 h 40 ;
- les connexions à la base de données sont saturées (100/100), les requêtes s'accumulent.

Autres faits : aucun déploiement ni changement ce week-end, trafic normal pour un lundi matin, beaucoup de requêtes identiques et très lentes vers la page des produits, disque à 61 %, mémoire à 74 %, autres applications internes normales.

## Analyse

Faits qui écartent des causes :

- serveur joignable au ping et applications internes normales : ni panne réseau générale, ni serveur éteint ;
- aucun déploiement et trafic normal : ni mise à jour ratée, ni pic de clients ;
- disque et mémoire loin de la saturation.

Hypothèse principale : une requête lente ou répétée vers la page des produits bloque les connexions à la base, les requêtes s'accumulent, le processeur sature, le site ne répond plus.

Priorité opérationnelle retenue :

1. Rétablir l'accès à Maya23 le plus rapidement possible.
2. Identifier précisément la requête ou le processus responsable.
3. Éviter une nouvelle saturation.
4. Conserver les journaux pour déterminer la cause racine.

## Réponse dans les 10 premières minutes

- Capturer avant tout redémarrage : journaux, requêtes en cours, processus qui consomment, heure exacte de début.
- Identifier la requête lente répétée et la limiter ou la mettre en pause proprement, plutôt que tuer toutes les connexions.
- Activer une page d'attente ou un mode dégradé et informer les utilisateurs avec un délai estimé.
- Surveiller le retour : processeur, connexions à la base, temps de réponse.
- Vérifier que les commandes et les stocks restent cohérents.

Erreurs évitées :

- redémarrage immédiat sans collecte des preuves ;
- suppression massive des connexions SQL ;
- augmentation arbitraire de la limite des connexions ;
- suppression ou modification des données ;
- déploiement précipité d'un correctif non testé.

## Prévention

Surveillance à mettre en place :

- contrôle automatique de disponibilité de la boutique ;
- tableau de bord CPU, RAM, SQL et temps de réponse ;
- surveillance spécifique de la page des produits et du parcours de commande.

Quatre protections supplémentaires :

1. Rate limiting : empêcher les appels excessifs.
2. Cache : éviter de solliciter inutilement la base.
3. Connection pooling : contrôler le nombre de connexions SQL.
4. Tests de charge : simuler plusieurs utilisateurs simultanés pour vérifier la résistance de la boutique.

Rapport d'incident documenté avec chronologie, symptômes, cause racine, mesures correctives et recommandations.

## Leçons retenues

- Rétablir d'abord, comprendre ensuite, sans perdre les preuves.
- Trois alertes simultanées racontent souvent une seule chaîne de cause à effet : la requête lente sature la base, la base sature le processeur, le site tombe.
- Les faits qui écartent des causes valent autant que les indices positifs.
- La cohérence métier (commandes, stocks) fait partie de la réponse technique.
- Règles d'alerte proposées : site muet plus de 2 minutes, processeur au-dessus de 85 % pendant 5 minutes, connexions base au-dessus de 80 % de la limite, temps de réponse de la page produits au-dessus du seuil habituel.

Portfolio du lab : 5 incidents sur 5.
