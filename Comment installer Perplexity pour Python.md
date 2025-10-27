<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Comment installer Perplexity pour Python

Pour installer Perplexity pour Python, la méthode la plus rapide est d'utiliser le package officiel `perplexityai` ou de passer par le SDK OpenAI compatible. Voici les étapes détaillées:[^1][^2][^3][^4]

### Installation du package officiel avec pip

Dans votre terminal ou prompt de commande, exécutez :

```
pip install perplexityai
```


### Configuration de la clé API

1. Créez un compte sur Perplexity et rendez-vous dans la section "API Keys" pour générer votre clé.
2. Ajoutez-la comme variable d’environnement :
    - Sur Windows :

```
setx PERPLEXITY_API_KEY "votre_cle_api"
```

    - Sur Mac/Linux :

```
export PERPLEXITY_API_KEY=votre_cle_api
```

3. Vous pouvez aussi stocker la clé dans un fichier `.env` et utiliser la bibliothèque `python-dotenv` pour la charger dans vos scripts.[^1]

### Exemple de code Python

```python
import os
from perplexity import Perplexity

client = Perplexity() # Utilise automatiquement la clé PERPLEXITY_API_KEY
search = client.search.create(
    query="Dernières avancées de l'intelligence artificielle",
    max_results=5
)
for result in search.results:
    print(f"{result.title}: {result.url}")
```


### Alternatives communautaires

Vous pouvez installer des packages communautaires comme `perplexityai` depuis GitHub :

```
pip install git+https://github.com/nathanrchn/perplexityai.git
```


***

En suivant ces étapes, vous serez prêt à utiliser l’API Perplexity dans vos projets Python, qu’il s’agisse d’automatisation, de scraping ou d’intégration avec d’autres outils.[^4][^2][^1][^3]
<span style="display:none">[^10][^11][^12][^13][^14][^15][^16][^17][^18][^19][^20][^5][^6][^7][^8][^9]</span>

<div align="center">⁂</div>

[^1]: https://docs.perplexity.ai/guides/perplexity-sdk

[^2]: https://github.com/nathanrchn/perplexityai

[^3]: https://pydigger.com/pypi/perplexityai

[^4]: https://brightdata.fr/blog/donnees-web/web-scraping-with-perplexity

[^5]: https://docs.perplexity.ai/getting-started/quickstart

[^6]: https://pypi.org/project/PerplexiPy/

[^7]: https://github.com/RMNCLDYO/perplexity-ai-toolkit

[^8]: https://blog.inductorsoftware.com/Perplexity/home/pxHowTo/pxHowTo012Install/

[^9]: https://pydigger.com/pypi/PerplexityIPYNB

[^10]: https://www.youtube.com/watch?v=Wi1nRIXDWfY

[^11]: https://brightdata.com/blog/web-data/web-scraping-with-perplexity

[^12]: https://pypi.org/project/perplexity-mcp/

[^13]: https://github.com/helallao/perplexity-ai

[^14]: https://zuplo.com/learning-center/perplexity-api

[^15]: https://python.langchain.com/docs/integrations/providers/perplexity/

[^16]: https://www.youtube.com/watch?v=jnCjlwB-Rew

[^17]: https://www.youtube.com/watch?v=rf4kwWUgGSc

[^18]: https://www.piwheels.org/project/perplexityai/

[^19]: https://pydigger.com/pypi/Helpingperplexityai

[^20]: https://cime-software.github.io/perplexipy/perplexipy.html

