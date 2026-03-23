# Auto-Job-Hunter : Workflow n8n de Recherche d'Emploi Automatisée

Un système complet construit sur [n8n](https://n8n.io/) pour automatiser la recherche d'alternance ou d'emploi. Ce workflow scrape les offres, les filtre intelligemment, les note, et utilise l'Intelligence Artificielle (LLM) pour préparer vos candidatures avant de vous alerter sur Telegram.

L'architecture est pensée "FinOps" : un algorithme déterministe (gratuit) filtre et note des centaines d'offres en amont, et l'API IA (payante) n'est déclenchée que pour les offres les plus pertinentes.

## Fonctionnalités Principales

* **Multi-Scraping :** Récupération automatique via Apify (LinkedIn, Indeed, HelloWork) et l'API publique "La Bonne Alternance".
* **Smart Filter & Scoring :** Un script JavaScript sur-mesure élimine les offres hors-sujet et attribue un "Smart Score" (/100) basé sur vos mots-clés (technologies cibles, localisation, niveau d'études).
* **Génération IA (OpenRouter) :** Pour les offres validées (Score > 70), le workflow fait appel à un LLM (ex: Kimi, Claude, GPT) pour rédiger une lettre de motivation sur-mesure et un message d'accroche LinkedIn percutant.
* **Alertes Temps Réel :** Notification Telegram avec le résumé de l'offre, le score, et une alerte "PREMIUM" pour les matchs parfaits (Score > 85).
* **CRM Notion :** Synchronisation automatique de toutes les offres qualifiées dans un tableau de bord Notion avec les brouillons de l'IA prêts à l'emploi.

## Prérequis

Pour déployer ce workflow, vous aurez besoin de :
1. Une instance **n8n** (Cloud ou Auto-hébergée).
2. Un compte **Apify** (pour les acteurs de scraping de job boards).
3. Une clé API **OpenRouter** (pour la génération de texte par l'IA).
4. Un compte **Notion** avec une base de données préparée (voir structure ci-dessous).
5. Un bot **Telegram** (créé via BotFather).

## Structure de la base de données Notion

Avant d'importer le workflow, créez une base de données Notion avec **exactement** ces colonnes (et respectez le type) :

* **Entreprise** (Type : `Title`)
* **Score IA** (Type : `Number`)
* **Analyse IA** (Type : `Text`) - *Contient les raisons du score*
* **Source** (Type : `Multi-select`)
* **Date détection** (Type : `Date`)
* **Statut** (Type : `Multi-select` - Options : *🔥 PREMIUM, À postuler, À vérifier, Rejetée*)
* **LM requise** (Type : `Checkbox`)
* **Poste** (Type : `Text` ou `Rich text`) - *Description de l'offre*
* **Lien offre** (Type : `URL`)
* **Stack tech** (Type : `Text`)
* **Type entreprise** (Type : `Text`)
* **Brouillon LinkedIn** (Type : `Text`)
* **Brouillon LM** (Type : `Text`)

## Installation

1. Clonez ce repository ou copiez le contenu du fichier `workflow.json`.
2. Dans n8n, créez un nouveau workflow, cliquez sur le menu en haut à droite (les trois points) et sélectionnez **Import from File** (ou collez le JSON sur le canevas).
3. Connectez vos "Credentials" pour chaque nœud le demandant (Notion, Telegram, HTTP Requests pour OpenRouter, Apify).

## Configuration & Personnalisation

Le workflow est un template générique. Vous devez l'adapter à votre profil :

### 1. Le Filtrage Binaire (Nœud : `Smart Pre-Filter`)
Ouvrez le nœud et modifiez les constantes au début du code JavaScript :
```javascript
const locationKeywords = ['paris', '75', 'lyon']; // Votre zone géographique
const contractKeywords = ['alternance', 'cdi']; // Votre type de contrat recherché
const techKeywords = ['devops', 'python', 'aws', 'docker']; // Vos compétences clés
const excludeLevels = ['bts', 'bac+2']; // Les mots-clés éliminatoires 
```
2. L'Algorithme de Scoring (Nœud : Score Offres)
Ajustez les points de bonus/malus selon ce qui est important pour vous :

JavaScript
// Exemple : Bonus fort si la stack technique correspond parfaitement
```
if (fullText.includes('kubernetes')) { score += 10; reasons.push('K8s'); }
if (fullText.includes('terraform')) { score += 8; reasons.push('Terraform'); }
```
3. Les requêtes de Scraping
Mettez à jour les mots-clés de recherche dans les paramètres "Body" des nœuds Apify (remplacez les [VOTRE_MOT_CLE] par votre cible, ex: "Alternance Cloud").

4. Les Prompts IA (Nœuds : HTTP Request)
Dans les nœuds qui appellent OpenRouter, modifiez le prompt système pour donner à l'IA votre vrai profil (Votre école, votre année d'études, votre ton préféré) afin que les lettres de motivation sonnent comme vous.

📜 Licence
Ce projet est sous licence MIT. Sentez-vous libre de le forker, de le modifier et de l'améliorer !
