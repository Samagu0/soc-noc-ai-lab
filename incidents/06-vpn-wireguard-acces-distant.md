# Incident 06 — VPN WireGuard et accès distant sécurisé (simulation)

Date : 2026-12-22
Type : exercice de conception et de réponse à incident, données simulées uniquement.

## Scénario

Une PME fictive, Bureau-Test, compte 6 employés. Deux travaillent parfois depuis la maison et doivent accéder aux fichiers partagés du bureau. Ils envoient aujourd'hui les fichiers par e-mail et WhatsApp. La patronne demande une solution sécurisée, simple et peu coûteuse.

## Question 1 — Pourquoi WireGuard, et ses limites

Réponse de Maimouna, validée :

- Authentification des pairs grâce aux clés cryptographiques : seuls les appareils avec la bonne clé entrent.
- Confidentialité et intégrité des données pendant le trajet, dans le tunnel chiffré entre la maison et le bureau.
- Accès aux fichiers partagés sans les disperser par e-mail et WhatsApp, où ils restent copiés partout.

Ce que le VPN ne protège pas, selon Maimouna :

- Un ordinateur déjà infecté par un malware.
- Les mots de passe compromis.
- Les fichiers supprimés ou modifiés par un utilisateur malveillant autorisé.
- Les attaques de phishing.
- Les mauvaises configurations du serveur ou des permissions de partage.
- Les données une fois qu'elles sont accessibles sur le poste utilisateur.

Réflexe ajouté : le VPN donne l'accès au réseau, il ne décide pas qui a le droit de voir quel dossier. Les permissions de partage restent indispensables.

## Question 2 — Gestion des clés

Principe validé : une paire de clés par employé et par appareil, jamais une clé partagée. La clé privée reste sur l'appareil de l'employé, seule la clé publique est enregistrée sur le serveur.

Téléphone perdu, procédure de Maimouna :

1. Révoquer sa clé publique sur le serveur WireGuard.
2. Vérifier les dernières connexions et rechercher une activité suspecte.
3. Générer une nouvelle paire de clés sur le nouvel appareil.
4. Enregistrer uniquement sa nouvelle clé publique sur le serveur.
5. Tester la connexion et les permissions.

Départ d'un employé, procédure de Maimouna :

1. Supprimer immédiatement son pair du serveur WireGuard.
2. Révoquer ses autres accès professionnels.
3. Retirer ses permissions sur les dossiers partagés.
4. Vérifier les journaux de connexion.
5. Récupérer le matériel professionnel et appliquer la procédure de sortie.

## Question 3 — Connexion suspecte

Journal WireGuard, un dimanche à 3 h 12 : connexion réussie avec la clé de l'employée Awa, depuis une adresse IP inconnue à l'étranger, puis accès au dossier Comptabilité pendant 20 minutes. Awa dit qu'elle dormait.

Ordre d'intervention SOC de Maimouna :

1. Contenir : révoquer la clé d'Awa sur le serveur, empêcher la poursuite de l'attaque.
2. Préserver : protéger les journaux WireGuard et d'accès aux fichiers.
3. Communiquer : informer la patronne et Awa.
4. Investiguer : mesurer l'étendue, chercher ce qui a été consulté ou copié dans Comptabilité.
5. Élargir : vérifier les autres comptes et les autres clés, rechercher d'éventuelles connexions anormales, des clés compromises ou des activités suspectes sur les autres comptes.

## Prévention mise en place après l'incident

Selon Maimouna :

- Des alertes sur les connexions inhabituelles.
- Une surveillance des accès aux dossiers sensibles.
- Des contrôles réguliers des clés enregistrées.
- Une politique de sauvegarde vérifiée.
- Une revue périodique des accès VPN.

## Suite

Refaire l'exercice en vrai sur le ThinkPad quand l'écran externe sera branché : serveur WireGuard de lab, un pair téléphone, journaux de connexion, alerte sur connexion inhabituelle. Aucune donnée réelle, aucun réseau client.
