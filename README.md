# ÉcoPay

**Les frais de scolarité de votre école, suivis et encaissés sans cahier ni Excel.**

ÉcoPay est un logiciel en ligne (SaaS) de gestion et d'encaissement des frais de scolarité, pensé pour les **écoles privées d'Afrique de l'Ouest**.

 **Accéder au site : [https://ecopay-services.vercel.app](https://ecopay-services.vercel.app)**

Essai gratuit de **15 jours**, sans engagement.

---

## Le problème

À chaque rentrée et à chaque échéance, les directeurs et les comptables passent des heures à répondre aux mêmes questions : qui a déjà payé ? Qui est en retard ? Combien reste-t-il à encaisser ? Ils s'appuient pour cela sur des cahiers, des reçus papier et des fichiers Excel.

ÉcoPay automatise tout ce travail.

## Fonctionnalités

### Pour l'école
- **Prise en main guidée** : une visite guidée à la première connexion, et une checklist « Bien démarrer » qui se coche toute seule.
- **Suivi en temps réel** : soldes calculés automatiquement à chaque paiement, tranche par tranche (statuts : soldé, à jour, partiel, en retard), avec la **tranche en cours** de chaque élève.
- **Élèves en quelques minutes** : import depuis un fichier Excel, ou ajout un par un.
- **Grille de frais** par classe, avec des tranches, des échéances et des réductions (fratrie, bourses…).
- **Vos modes de paiement** : numéros Mobile Money MTN, Moov et Celtiis de l'école, paiement en espèces (lieu, horaires), virement.
- **Paiement au guichet** avec reçu PDF numéroté.
- **Paiement en ligne par Mobile Money** avec le compte **FedaPay ou CinetPay** de l'école, au choix (l'application conseille le service qui accepte le plus d'opérateurs dans le pays). L'argent arrive directement sur le compte de l'école.
- **Messages aux parents par email ou WhatsApp** : modèles prêts (lien de paiement, Mobile Money, espèces, reçu), modifiables avant l'envoi ; relance WhatsApp de plusieurs parents à la suite ; historique de toutes les relances.
- **Rappels automatiques** aux parents avant et après chaque échéance, avec le lien de paiement.
- **Relevés et justificatifs** : relevé de paiements en PDF et documents envoyés au parent par la messagerie ou par email.
- **Recherche globale** d'un élève par nom, matricule, téléphone ou email du parent.
- **Console** : des commandes rapides pour agir sur plusieurs élèves d'un coup (relancer, envoyer un relevé, inviter les parents).
- **Tableau de bord** : encaissements, taux de recouvrement, classes les plus en retard.
- **Rapports** : Excel, PDF statistique, PDF des impayés, CSV.
- **Clôture d'année sécurisée** : fenêtre d'avertissement, saisie du nom de l'école et code reçu par email.
- **Travail en équipe** : directeur et comptable, chacun avec ses propres droits.

### Pour les parents
- **Un espace parent** (sur invitation de l'école) : pour chaque enfant, même dans plusieurs écoles, le solde, les tranches, les retards et tous les reçus.
- Paiement en ligne par Mobile Money, sans application à installer.
- **Messagerie avec l'école**, avec envoi de documents (par exemple la capture d'un paiement Mobile Money).
- Reçu envoyé automatiquement après chaque paiement.

### Pour tout le monde
- **Assistant d'aide** gratuit dans chaque espace, et transmission de la question à l'équipe ÉcoPay si besoin.
- **Proposer une fonctionnalité** directement depuis l'application.
- **Mon compte** : chacun modifie son nom, son téléphone et son mot de passe.
- **Pas d'emails inutiles** : un email seulement pour l'important (reçus, relances, rappels, invitations).

### Programme de parrainage
- Toute personne peut devenir parrain : après validation, elle reçoit un lien personnel et touche **10 % des abonnements** des écoles qu'elle amène, tant qu'elles restent abonnées.

### Sécurité et confidentialité
- Chaque école est strictement isolée des autres, avec un contrôle au niveau de la base de données.
- Les clés de paiement des écoles sont chiffrées.
- Un paiement en ligne n'est confirmé qu'après vérification du statut et du montant auprès du service de paiement, et un même paiement ne peut jamais être compté deux fois.
- Les paiements ne sont jamais supprimés : une annulation garde le motif et son auteur.
- Données hébergées en Europe, avec une politique de confidentialité disponible sur le site.

## Pays

Disponible aujourd'hui dans **7 pays** de la zone franc CFA, avec le Mobile Money de chacun :

| Pays | Mobile Money |
|---|---|
| 🇧🇯 Bénin | MTN, Moov, Celtiis |
| 🇨🇮 Côte d'Ivoire | Orange Money, MTN, Moov, Wave |
| 🇹🇬 Togo | Mixx by Yas, Flooz |
| 🇸🇳 Sénégal | Orange Money, Wave, Mixx by Yas |
| 🇧🇫 Burkina Faso | Orange Money, Moov, Wave |
| 🇲🇱 Mali | Orange Money, Moov, Wave |
| 🇳🇪 Niger | Airtel Money, Moov |

Bientôt : Guinée-Bissau, Guinée, Ghana, Nigeria, Cameroun, Gabon.

## Tarifs

| Taille de l'école | Prix par mois |
|---|---|
| Jusqu'à 150 élèves | 7 500 FCFA |
| De 151 à 400 élèves | 15 000 FCFA |
| Plus de 400 élèves | 25 000 FCFA |

L'abonnement se prend pour 1, 3 ou 10 mois. Sur 10 mois, 2 mois sont offerts.

## Fonctionnalités à venir

- **Rappels par SMS** en plus des emails.
- **WhatsApp automatique** : reçus et rappels envoyés sans action de l'école (aujourd'hui, l'école appuie elle-même sur « Envoyer »).
- **Nouveaux pays** : Guinée-Bissau, puis les pays à autre monnaie (Guinée, Ghana, Nigeria) et l'Afrique centrale (Cameroun, Gabon).
- **Groupes d'écoles (« domaines »)** : un tableau de bord consolidé pour un promoteur qui gère plusieurs établissements, le transfert d'élèves entre écoles du groupe et des réductions de fratrie partagées.
- **Passage à l'année suivante en un clic** : les classes sont recréées et les élèves réinscrits.
- **Application mobile installable** avec un mode hors-ligne pour la saisie au guichet.
- **Connexion au « Gestionnaire de SaaS »** : une API d'administration enrichie (filtres, notifications).
- **Nom de domaine dédié** et emails envoyés depuis ce domaine.

---

© ÉcoPay · Ernest AFATON — Le code source de l'application est privé.
