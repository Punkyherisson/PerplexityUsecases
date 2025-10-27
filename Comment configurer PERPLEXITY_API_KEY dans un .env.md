<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Comment configurer PERPLEXITY_API_KEY dans un .env

Pour configurer la variable `PERPLEXITY_API_KEY` dans un fichier `.env` pour Python, suivez ces étapes simples afin de sécuriser et automatiser l’accès à l’API Perplexity dans vos scripts:[^1][^2]

### Création et configuration du fichier .env

1. Créez un fichier nommé `.env` à la racine de votre projet Python.
2. Dans ce fichier, ajoutez la ligne suivante :
```
PERPLEXITY_API_KEY=VotreCleAPI
```

Remplacez `VotreCleAPI` par la clé générée dans l’interface Perplexity.

### Chargement automatique de la clé dans Python

Pour charger la variable d’environnement dans votre script, installez la bibliothèque `python-dotenv` :

```
pip install python-dotenv
```

Ajoutez les lignes suivantes au début de votre script Python :

```python
import os
from dotenv import load_dotenv

load_dotenv()  # Charge automatiquement les variables du fichier .env

api_key = os.getenv("PERPLEXITY_API_KEY")
print(api_key)  # Vérifie que la clé est bien chargée
```


***

Ainsi, votre clé API est sécurisée, votre code reste propre et adaptable, et vous pouvez utiliser toutes les fonctionnalités de Perplexity dans Python facilement.[^1][^2]

<div align="center">⁂</div>

[^1]: https://docs.perplexity.ai/guides/perplexity-sdk

[^2]: https://pydigger.com/pypi/perplexityai

