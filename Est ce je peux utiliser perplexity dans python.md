<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Est ce je peux utiliser perplexity dans python

Oui, il est possible d’utiliser Perplexity dans Python grâce à son API officielle et à des bibliothèques tierces, ce qui permet d’intégrer ses fonctionnalités directement dans des scripts et projets Python.[^2][^5][^6][^7][^8]

### Utilisation de l’API officielle Perplexity

- Obtenez une clé d’API en créant un compte sur Perplexity et rendez-vous dans les paramètres API.[^6][^8]
- Installez le SDK OpenAI ou utilisez la bibliothèque `requests` avec Python.
- Configurez le client pour pointer vers l’URL de Perplexity et inclure votre clé API.

Exemple avec le SDK OpenAI :

```python
from openai import OpenAI
client = OpenAI(api_key="YOUR_API_KEY", base_url="https://api.perplexity.ai")
response = client.chat.completions.create(
    model="mistral-7b-instruct",
    messages=[
        {"role": "system", "content": "Assistant"},
        {"role": "user", "content": "Bonjour!"},
    ],
)
print(response)
```


### Bibliothèques Python tierces

- Des packages comme `perplexityai` ou `perplexipy` existent sur GitHub et PyPI pour simplifier l’intégration. Ils proposent des fonctions prêtes à l’emploi pour interroger Perplexity et gérer les résultats.[^7][^2]
- Exemple d’utilisation avec le package `perplexityai` :

```python
from perplexity import Perplexity
perplexity = Perplexity()
answer = perplexity.search("Quelle est la capitale de la France ?")
for a in answer:
    print(a)
perplexity.close()
```


### Documentation et guides recommandés

- Consultez les guides de démarrage et la documentation officielle pour des exemples détaillés et actualisés adaptés à vos cas d’usage.[^3][^8][^6]
- Les tutoriels vidéo et articles de blog proposent souvent des cas pratiques d’intégration avec Python, des astuces et du code étape par étape.[^4][^9]

En résumé, Perplexity propose une API facile à connecter pour Python, de la documentation étape par étape et plusieurs bibliothèques pour faciliter votre développement.[^8][^5][^6][^7][^2]
<span style="display:none">[^1][^10]</span>

<div align="center">⁂</div>

[^1]: https://www.eesel.ai/blog/perplexity-ai-api

[^2]: https://github.com/nathanrchn/perplexityai

[^3]: https://docs.perplexity.ai/getting-started/quickstart

[^4]: https://www.youtube.com/watch?v=rf4kwWUgGSc

[^5]: https://brightdata.com/blog/web-data/web-scraping-with-perplexity

[^6]: https://www.byteplus.com/en/topic/419675

[^7]: https://pypi.org/project/PerplexiPy/

[^8]: https://www.perplexity.ai/hub/blog/introducing-pplx-api

[^9]: https://zuplo.com/learning-center/perplexity-api

[^10]: https://apify.com/winbayai/perplexity-ai/api/python

