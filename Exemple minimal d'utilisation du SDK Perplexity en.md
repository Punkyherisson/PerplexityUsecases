<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Exemple minimal d'utilisation du SDK Perplexity en Python

Voici un exemple minimal d’utilisation du SDK Perplexity en Python, en supposant que votre variable d’environnement `PERPLEXITY_API_KEY` est correctement configurée dans un fichier `.env` ou dans le système:[^1][^2]

```python
from perplexity import Perplexity

client = Perplexity()  # Initialisation automatique avec la clé API

result = client.search.create(query="Quelle est la capitale de la France ?")
for r in result.results:
    print(r.title, r.url)
```

Cet exemple recherche une question simple et affiche les titres et URLs des réponses trouvées par Perplexity. Vous pouvez remplacer la question selon votre besoin. Aucune autre configuration n’est nécessaire pour commencer : tout est géré automatiquement à partir de la clé API chargée en variable d’environnement.[^2][^1]

<div align="center">⁂</div>

[^1]: https://docs.perplexity.ai/guides/perplexity-sdk

[^2]: https://pydigger.com/pypi/perplexityai

