
# 📊 Sales Performance Analytics – Power BI

## 📌 Présentation du projet

**Sales Performance Analytics** est un projet de Business Intelligence réalisé avec **Microsoft Power BI**. Il a pour objectif d'analyser les performances commerciales à travers un tableau de bord interactif permettant de suivre les ventes, les produits, les clients et les revendeurs.

Ce projet permet de transformer les données commerciales en indicateurs et visualisations facilitant la compréhension des résultats et la prise de décision.

## 🎯 Objectifs du projet

- Analyser l'évolution du chiffre d'affaires.
- Suivre les bénéfices et les marges bénéficiaires.
- Identifier les produits les plus performants.
- Analyser le comportement des clients.
- Évaluer les performances des revendeurs.
- Présenter les résultats à travers des visualisations interactives.

## 🛠️ Technologies utilisées

| Technologie | Utilisation |
|---|---|
| Microsoft Power BI | Création du tableau de bord |
| Power Query | Préparation et transformation des données |
| DAX | Création des mesures et indicateurs |
| Excel | Source de données |

## 📊 Structure du tableau de bord

Le rapport Power BI est organisé en quatre pages principales.

### 1. Vue d'ensemble des ventes

Cette page présente une vision globale des performances commerciales.

**Indicateurs clés (KPI) :**
- Total Sales
- Gross Profit
- Profit Margin
- Total Orders

**Visualisations :**
- Évolution mensuelle des ventes.
- Ventes par catégorie de produits.
- Ventes totales par pays.

![Vue d'ensemble](screenshots/Overview.png)

### 2. Analyse des produits

Cette page permet d'étudier les performances des différentes catégories et des produits.

**Visualisations :**
- Ventes totales par catégorie de produits.
- Top 10 des produits les plus vendus en quantité.
- Bénéfice brut par catégorie de produits.
- Marge bénéficiaire par catégorie de produits.

![Analyse des produits](screenshots/products.png)

### 3. Analyse des clients

Cette page permet d'analyser les ventes et la répartition géographique des clients.

**Visualisations :**
- Top 10 des clients par chiffre d'affaires.
- Chiffre d'affaires par pays des clients.
- Répartition des clients par pays.
- Ventes moyennes par client et par pays.

![Analyse des clients](screenshots/customers.png)

### 4. Analyse des revendeurs

Cette page est consacrée à l'évaluation des performances des revendeurs.

**Visualisations :**
- Top 10 des revendeurs par chiffre d'affaires.
- Chiffre d'affaires par pays des revendeurs.
- Répartition des revendeurs par pays.
- Top 10 des revendeurs par bénéfice brut.

![Analyse des revendeurs](screenshots/resellers.png)

## 📈 Indicateurs clés

Les principales mesures DAX utilisées dans le projet sont :

| Indicateur | Description |
|---|---|
| Total Sales | Chiffre d'affaires total |
| Total Cost | Coût total |
| Gross Profit | Bénéfice brut |
| Profit Margin | Marge bénéficiaire |
| Total Quantity | Quantité totale vendue |
| Total Orders | Nombre total de commandes |
| Total Products | Nombre total de produits |
| Total Customers | Nombre total de clients |
| Total Resellers | Nombre total de revendeurs |
| Average Order Value | Valeur moyenne des commandes |
| Sales YTD | Ventes cumulées depuis le début de l'année |
| Average Sales per Customer | Ventes moyennes par client |

## 🔎 Fonctionnalités interactives

Le tableau de bord propose des filtres interactifs permettant d'explorer les données selon différentes dimensions, notamment :

- La période.
- Le pays.
- La catégorie de produits.

Les visualisations s'actualisent dynamiquement selon les filtres sélectionnés.

## 🗂️ Modèle de données

Le projet repose sur plusieurs tables organisées pour permettre l'analyse des données commerciales :

- Sales
- Product
- Customer
- Reseller
- Date
- Sales Territory
- Sales Order
- Measures

## 📁 Organisation du dépôt

```text
Sales-Performance-Analytics/
│
├── data/
│   └── Fichier_source.xlsx
│
├── report/
│   └── AdventureWorks Sales Analytics.pbix
│
├── screenshots/
│   ├── Overview.png
│   ├── products.png
│   ├── customers.png
│   └── resellers.png
│
└── README.md
```

## 🚀 Utilisation du projet

Pour consulter le projet :

1. Cloner ou télécharger ce dépôt GitHub.
2. Ouvrir le fichier `AdventureWorks Sales Analytics.pbix` avec Microsoft Power BI Desktop.
3. Vérifier la configuration de la source de données si nécessaire.
4. Actualiser les données.
5. Explorer les différentes pages du tableau de bord.

## 👨‍💻 Réalisation

Projet réalisé dans le cadre de l'apprentissage de la Business Intelligence et de l'analyse des données avec Microsoft Power BI.

---

⭐ **Sales Performance Analytics – Transforming Sales Data into Insights.**
