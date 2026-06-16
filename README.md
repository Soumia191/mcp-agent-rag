# MCP Agent RAG - Système d'Agent IA Distribué

Un système d'agent IA intelligent qui utilise le protocole MCP (Model Context Protocol) pour communiquer avec plusieurs serveurs d'outils. L'agent peut rechercher des informations sur le web et accéder à des données structurées via une architecture distribuée.

## 🎯 Objectif

Ce projet TP démontre la création d'un agent IA capable de :
- Traiter les requêtes utilisateur en langage naturel
- Utiliser dynamiquement des outils externes (recherche web, base de données)
- Communiquer via le protocole MCP pour une architecture distribuée et modulaire
- Générer des réponses intelligentes basées sur les résultats des outils

## 🏗️ Architecture

Le projet est composé de deux parties principales :

### 1. **MCP Server** (`mcp-server.py`)
Serveur qui expose des outils via le protocole MCP :
- **`get_employee_info(name)`** - Récupère les informations d'un employé
- **`search(query)`** - Recherche sur le web via Tavily Search

### 2. **Agent Graph** (`agent_graph.py`)
Client agent qui :
- Se connecte au serveur MCP
- Récupère les outils disponibles
- Utilise LangChain + GPT-4o-mini pour créer un agent intelligent
- Traite les requêtes utilisateur de manière interactive

## 🚀 Installation

### Prérequis
- Python 3.13+
- Clés API : OpenAI et Tavily

### Étapes d'installation

```bash
# Cloner le repository
git clone https://github.com/Soumia191/mcp-agent-rag.git
cd mcp-agent-rag

# Créer un environnement virtuel
python -m venv venv
source venv/bin/activate  # Sur Windows: venv\Scripts\activate

# Installer les dépendances
pip install -e .
```

### Configuration

Créer un fichier `.env` à la racine du projet :
```
OPENAI_API_KEY=votre_clé_openai
TAVILY_API_KEY=votre_clé_tavily
```

## 📋 Utilisation

### Démarrer le serveur MCP

```bash
python mcp-server.py
```

Le serveur démarre sur `http://localhost:24000/mcp`

### Lancer l'agent interactif

Dans un autre terminal :
```bash
python agent_graph.py
```

L'agent démarre une boucle interactive où vous pouvez poser des questions :
```
Question: Quels sont les dernières innovations en IA?
...
Question: Quelles sont les infos sur Jean?
...
Question: exit  # Pour quitter
```

## 📦 Dépendances principales

- **langchain** - Framework pour les agents IA
- **langchain-openai** - Intégration OpenAI
- **langchain-mcp-adapters** - Adaptateurs pour le protocole MCP
- **langchain-tavily** - Intégration Tavily Search
- **mcp** - Model Context Protocol
- **python-dotenv** - Gestion des variables d'environnement

## 📁 Structure du projet

```
├── agent_graph.py       # Client agent avec boucle interactive
├── mcp-server.py        # Serveur MCP exposant les outils
├── main.py              # Point d'entrée principal
├── graph.ipynb          # Notebook Jupyter pour exploration
├── pyproject.toml       # Configuration du projet
└── README.md            # Ce fichier
```

## 🔗 Repository GitHub

[https://github.com/Soumia191/mcp-agent-rag](https://github.com/Soumia191/mcp-agent-rag)

## 💡 Cas d'usage

- Chatbot intelligent avec accès à des outils externes
- Système de recherche augmenté par IA
- Agent autonome capable de prendre des décisions basées sur plusieurs sources

## 🛠️ Améliorations futures

- Ajouter une base de données vectorielle pour le RAG
- Implémenter un système de cache pour les requêtes
- Ajouter plus d'outils au serveur MCP
- Interface web pour l'agent
- Logging et monitoring avancés

## 📝 Licence

À définir

## ✨ Auteur

Soumia Abbassi
