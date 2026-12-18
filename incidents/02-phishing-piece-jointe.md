# Incident 02 — Phishing et pièce jointe malveillante simulés

- Date : 18 décembre 2026
- Type : SOC
- Gravité : élevée
- Statut : simulé, entreprise fictive inspirée de Maya23

## Ce qui s'est passé

Un employé a reçu un e-mail semblant venir de la facturation d'Auchan, annonçant une facture impayée à régulariser sous 2 heures, avec une pièce jointe Word à macros.

Un autre employé a ouvert la pièce jointe et activé les macros. Depuis, son poste contacte un domaine inconnu toutes les 60 secondes, comportement typique d'un poste compromis qui communique avec le serveur de l'attaquant (*beaconing*).

## Preuves

```text
De : facturation@auchann-senegal.com
Objet : URGENT - Facture impayée, régularisation sous 2 heures
Pièce jointe : Facture_Auchan_Decembre.docm
SPF : FAIL
DKIM : FAIL
DMARC : FAIL
Adresse IP d'envoi : 193.142.146.22 (hébergeur à l'étranger)
```

Indices de phishing :

- Domaine sosie `auchann-senegal.com`, avec deux « n », imitant Auchan
- Pression psychologique : délai de 2 heures et menace de suspension du compte fournisseur
- Pièce jointe `.docm` : document Word avec macros pouvant exécuter du code malveillant
- SPF en échec : le serveur d'envoi n'est pas autorisé par le domaine
- DKIM en échec : signature cryptographique invalide ou absente
- DMARC en échec : le message ne passe pas la politique d'authentification du domaine

Risques des macros activées : téléchargement de malware, cheval de Troie (RAT), vol d'identifiants, ransomware, accès distant pour l'attaquant.

## Règle de détection

Alerter et mettre en quarantaine tout e-mail externe avec pièce jointe à macros (`.docm`, `.xlsm`) lorsque SPF, DKIM ou DMARC échoue, ou lorsque le domaine expéditeur ressemble à un partenaire connu sans être le domaine officiel.

Alerter aussi sur les connexions régulières d'un poste vers un domaine inconnu, par exemple toutes les 60 secondes.

## Triage par IA

- Gravité proposée : élevée
- Confiance : forte pour le phishing, forte pour la compromission du poste ayant activé les macros
- Résumé : phishing ciblé avec domaine sosie et pièce jointe à macros, un poste compromis en communication régulière avec un domaine inconnu

## Réponse et actions

1. Demander aux employés de ne surtout pas ouvrir la pièce jointe.
2. Mettre l'e-mail en quarantaine et préserver les éléments techniques (en-têtes, pièce jointe, journaux).
3. Bloquer temporairement l'expéditeur et le domaine inconnu contacté par le poste compromis.
4. Rechercher les autres destinataires du même message et vérifier qui a ouvert le document ou activé les macros.
5. Isoler le poste compromis du réseau, sans l'éteindre, pour préserver les preuves.
6. Révoquer les sessions et changer les mots de passe du compte employé concerné, activer la double authentification.
7. Faire analyser la pièce jointe dans un environnement isolé, jamais sur un poste de travail.
8. Vérifier les sauvegardes avant toute restauration, en cas de ransomware.

## Ce qu'on améliore

- Bloquer par défaut les pièces jointes à macros venant de l'extérieur.
- Appliquer strictement SPF, DKIM et DMARC à la réception.
- Former le personnel à repérer les domaines sosies et la pression d'urgence.
- Procédure simple : en cas de doute, transférer le message à la personne sécurité avant d'ouvrir quoi que ce soit.

## Leçon apprise

L'urgence est l'arme du phishing : elle pousse à agir sans réfléchir. Le bon réflexe est inverse — ralentir, vérifier le domaine, et demander avant d'ouvrir.
