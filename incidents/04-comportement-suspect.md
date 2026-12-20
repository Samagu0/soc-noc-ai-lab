# Incident n°4 — Comportement suspect : beaconing et processus imité

Scénario simulé, données fictives. Exercice du lab SOC/NOC piloté par IA, réalisé les 19 et 20 décembre 2026.

## Situation

Mardi 14 h 20, le poste fictif `poste-compta` présente un comportement inhabituel :

- connexions sortantes vers `185.220.101.47` toutes les 60 secondes, 200 octets à chaque fois ;
- requêtes DNS vers des sous-domaines aléatoires de `domaine-inconnu.xyz` ;
- processus `svch0st.exe` lancé depuis `C:\Users\Public\Downloads` ;
- antivirus sans alerte ;
- l'employé a ouvert une facture reçue par e-mail la veille ;
- aucun comportement similaire observé sur les autres postes.

## Analyse

Trois indices prioritaires ont été retenus :

1. `svch0st.exe` imite le processus légitime `svchost.exe` (zéro à la place du « o ») et tourne depuis un dossier de téléchargement : signe classique d'imposture.
2. Des connexions sortantes régulières toutes les 60 secondes évoquent un beaconing vers un serveur de commande et contrôle (C2).
3. Des requêtes DNS vers des sous-domaines aléatoires peuvent cacher une exfiltration de données par DNS.

L'absence d'alerte antivirus ne prouve pas que le poste est sain. Le problème semble limité à `poste-compta`, sans preuve de propagation à ce stade.

## Réponse

### Contenir et préserver

Séquence retenue : isoler, préserver, alerter, investiguer.

- Isoler le poste du réseau tout en le laissant allumé, pour ne pas perdre les preuves en mémoire vive.
- Ne pas éteindre ni redémarrer, ne pas supprimer immédiatement `svch0st.exe`, ne pas lancer de nettoyage antivirus avant collecte.
- Ne pas reconnecter le poste avant validation, ne pas supprimer journaux ni traces réseau.
- Objectif double : contenir la menace et préserver les preuves.

### Étendre l'investigation

- Rechercher `185.220.101.47` et `domaine-inconnu.xyz` dans les journaux du pare-feu, du proxy et du serveur DNS : tout autre poste les ayant contactés est suspect.
- Rechercher la facture malveillante dans la messagerie : autres destinataires, ouvertures, activations de macros.
- Rechercher `svch0st.exe` et ses connexions régulières sur les autres postes.
- Sécuriser les comptes et sessions potentiellement compromis : connexions inhabituelles, révocation de sessions, changement de mots de passe.
- Rechercher les mouvements latéraux et les éventuelles exfiltrations, en étendant l'investigation à tous les systèmes accessibles depuis la machine compromise.
- Résultat dans le scénario : seul `poste-compta` est touché.

### Éradiquer et restaurer

Verdict de réponse à incident, en 6 phases :

1. Préservation des preuves.
2. Éradication de la menace.
3. Sécurisation des comptes.
4. Restauration des données.
5. Validation technique.
6. Retour en production surveillé.

Aucun poste ne revient sur le réseau avant assainissement et validation.

## Leçons retenues

- Un nom de processus presque identique à un processus légitime est un indice fort : vérifier l'orthographe et le chemin d'exécution.
- La régularité des connexions sortantes (beaconing) vaut signal d'alerte même avec de petits volumes.
- Le DNS peut servir de canal d'exfiltration : surveiller les sous-domaines aléatoires et les volumes de requêtes.
- Isoler ne veut pas dire éteindre : couper le réseau, garder le poste allumé, préserver la mémoire vive.
- Chercher les indicateurs de compromission (IOC) partout avant de conclure que l'incident est limité.
- Règle d'alerte proposée : plus de 10 connexions vers la même adresse externe à intervalles réguliers, ou requêtes DNS répétées vers des sous-domaines aléatoires d'un même domaine inconnu.

Portfolio du lab : 4 incidents sur 5.
