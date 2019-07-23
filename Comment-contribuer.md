# Le code

Le site est compilé à partir de 2 repositories sur github:
- https://github.com/okfnfr/dada-core contient la configuration
- https://github.com/okfnfr/dada-france-theme contient le design (images, CSS, etc...) ainsi que le texte des pages statiques (pages d'aide, etc...)

# Les serveurs

Nous avons 2 versions du site:
- https://opendada.fr le site principal
- https://dadastaging.okfn.fr le site de test/développement 

# Pour contribuer

Si vous savez utiliser github, faites vos changements dans une branche spécifique:

```bash
$ git clone https://github.com/okfnfr/dada-france-theme
$ cd dada-france-theme
$ git checkout dev
$ git checkout -b <nom-de-votre-nouvelle-branche>
```

Faites vos changements, puis:
```bash
$ git add .
$ git commit -m "commentaire"
$ git push
```

Puis ouvrez une Pull Request sur github en expliquant vos changements.

On mergera la PR sur la branche `dev`, qui sera automatiquement déployée sur le serveur de test par travis.
Lorsque tout le monde est satisfait des changements, on fera un merge de `dev` dans la branche `master`, qui sera déployée automatiquement sur le serveur principal.

Les déploiements prennent moins de 5 minutes, donc n'hésitez pas à faire de nombreuses petites PR, ce qui nous permettra de voir évoluer le site au cours de la journée.