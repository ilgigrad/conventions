# Python

Voici une série de conventions (à suivre) et d'anti-patterns (à éviter) pour écrire du code Python applicatif. Elles sont destinées à aider lors des revues de code, car les commentaires communs peuvent faire référence à une explication détaillée unique.

- [Rendre les signatures de fonction explicites](https://www.notion.so/Python-b19864de278f4174a14dafcd429d128e?pvs=21)
- [Importer des modules, pas des objets](https://www.notion.so/Python-b19864de278f4174a14dafcd429d128e?pvs=21)
- [Préférer les noms singuliers pour les classes](https://www.notion.so/Python-b19864de278f4174a14dafcd429d128e?pvs=21)
- [Nommer les éléments privés avec un underscore en début de nom](https://www.notion.so/Python-b19864de278f4174a14dafcd429d128e?pvs=21)
- [Éviter les collisions de noms avec un underscore en fin de nom](https://www.notion.so/Python-b19864de278f4174a14dafcd429d128e?pvs=21)
- [Imports de commodité](https://www.notion.so/Python-b19864de278f4174a14dafcd429d128e?pvs=21)
- [Logique applicative dans la couche d'interface](https://www.notion.so/Python-b19864de278f4174a14dafcd429d128e?pvs=21)
- [Gestion des exceptions](https://www.notion.so/Python-b19864de278f4174a14dafcd429d128e?pvs=21)
- [Ne pas ignorer les erreurs silencieusement](https://www.notion.so/Python-b19864de278f4174a14dafcd429d128e?pvs=21)
- [Docstrings](https://www.notion.so/Python-b19864de278f4174a14dafcd429d128e?pvs=21)
- [Docstrings vs commentaires](https://www.notion.so/Python-b19864de278f4174a14dafcd429d128e?pvs=21)
- [Préférer l'anglais américain pour nommer les choses](https://www.notion.so/Python-b19864de278f4174a14dafcd429d128e?pvs=21)
- [Timeouts pour les requêtes HTTP](https://www.notion.so/Python-b19864de278f4174a14dafcd429d128e?pvs=21)
- [Utiliser des types immuables lorsque la modification n'est pas nécessaire](https://www.notion.so/Python-b19864de278f4174a14dafcd429d128e?pvs=21)
- [Préférer attrs à dataclasses](https://www.notion.so/Python-b19864de278f4174a14dafcd429d128e?pvs=21)

## Rendre les signatures de fonction explicites

Spécifiez tous les paramètres que vous attendez de votre fonction autant que possible. Évitez `*args` et `**kwargs` (paramètres [var-positional et var-keyword](https://docs.python.org/3/glossary.html#term-parameter)) sans raison valable. Le code avec des signatures de fonction peu définies peut être difficile à utiliser, car il est peu clair quelles variables sont passées à la fonction.

```python
def do_something(**kwargs):  # Ne pas faire cela
    ...
```

Soyez explicite à la place :

```python
def do_something(foo: int, bar: str):
    ...
```

Cela inclut les fonctions qui encapsulent des fonctionnalités de bas niveau, telles que les méthodes de création de modèles :

```python
class MyModel(models.Model):
    ...

    @classmethod
    def new(cls, **kwargs):  # Ne pas faire cela.
        return cls.objects.create(**kwargs)
```

Faites plutôt ceci :

```python
class MyModel(models.Model):
    ...

    @classmethod
    def new(cls, foo: int, bar: str):
        return cls.objects.create(foo=foo, bar=bar)
```

Bien sûr, il existe de nombreux cas d'utilisation valables pour `**kwargs`, tels que rendre les tâches Celery compatibles en rétrocompatibilité, ou dans les vues basées sur des classes, mais ils ont un coût, donc utilisez-les avec parcimonie.

```python
class ChildObject(ParentObject):
    def method(self, foo, *args, bar=None, **kwargs):
        banana = do_something(foo,bar)
        response = super().method(*args, **kwargs)
        return f"{banana} + {response}"
```

### Utilisation de `**kwargs` dans les fonctions avec de nombreux paramètres

Une utilisation particulièrement tentante de `**kwargs` est lorsque qu'une fonction passe un grand nombre de paramètres, par exemple :

```python
def main():
    do_something(
        one=1, two=2, three=3, four=4, five=5, six=6, seven=7, eight=8, nine=9, ten=10
    )

def do_something(**kwargs):  # Ne pas faire cela.
    _validate(**kwargs)
    _execute(**kwargs)
```

Ce n'est pas une bonne utilisation des paramètres dynamiques, car cela rend le code encore plus difficile à comprendre.

Au minimum, spécifiez les paramètres explicitement. Cependant, beaucoup de fonctions paramétrées sont un signal de mauvais design, donc vous pourriez envisager de résoudre le problème sous-jacent en refactorant. Une option est la technique [Introduce Parameter Object](https://sourcemaking.com/refactoring/introduce-parameter-object), qui introduit une classe dédiée pour passer les données.

## Importer des modules, pas des objets

En général, vous devriez importer des modules plutôt que leurs objets. Au lieu de :

```python
from django.http import HttpResponse, HttpResponseRedirect, HttpResponseBadRequest
from django.shortcuts import render, get_object_or_404
```

privilégiez :

```python
from django import http, shortcuts
```

Cela maintient l'espace de noms du module plus propre et réduit le risque de collisions accidentelles. Cela rend également souvent le module plus concis et lisible.

De plus, cela favorise l'écriture de tests unitaires plus simples et isolés, car l'importation de modules fonctionne bien avec `mock.patch.object` pour falsifier/simuler/mock des collaborateurs *directs* du système testé. Utiliser l'importation plus générale `mock.patch` mène souvent à des tests d'intégration accidentels, car un collaborateur indirect (plusieurs appels plus loin) est patché.

Exemple :

```python
import mock
from somepackage import somemodule

@mock.patch.object(somemodule, "collaborator")
def test_a_single_unit(collaborator):
    somemodule.somefunction(1)
    collaborator.assert_called_with(value=1)
```

Souvenez-vous qu'à long terme, des tests d'intégration lents feront pourrir votre suite de tests. Des tests unitaires rapides et isolés maintiennent les choses en bonne santé.

### Quand importer des objets directement

Éviter d'importer des objets n'est pas une règle stricte. Parfois, cela peut nuire de manière significative à la lisibilité. C'est particulièrement le cas avec des objets couramment utilisés dans la bibliothèque standard. Quelques exemples où vous devriez importer l'objet directement :

```python
from decimal import Decimal
from typing import Optional, Tuple, Dict
from collections import defaultdict
```

## Préférer les noms singuliers pour les classes

Essayez d'utiliser des noms de classes au singulier. Cela rend généralement le code plus lisible, surtout lorsqu'on travaille avec des collections d'instances.

Cela s'applique également aux énumérations : par exemple, préférez `Weekday` à `Weekdays`, car il est grammaticalement correct de dire "cet objet est un jour de la semaine" et non "cet objet est des jours de la semaine".

### Exemple

Considérons une classe nommée avec un nom *pluriel* : `UserDetails`. Nommer une liste de ceux-ci est maladroit :

```python
user_details_list: list[UserDetails] = get_user_details_list(account)
```

Un nom au singulier tel que `UserProfile` est préférable, car nous pouvons simplement utiliser la forme plurielle pour la collection :

```python
user_profiles: list[UserProfile] = get_user_profiles(account)
```

### Conseils pour trouver un nom singulier quand vous avez un pluriel

- Comme alternative à `Options`, `Details` ou `Preferences`, vous pouvez utiliser `Profile` ou `Specification`.
- Un ajustement simple consiste à ajouter un nom décrivant une collection (comme `Set` ou `Batch`) à la fin d'un nom de classe. Par exemple, `EventBatch` est préférable à `Events`.
- [Consultez un thésaurus](https://www.thesaurus.com/) - il y a peut-être déjà une forme singulière que vous pouvez utiliser.

## Nommer les éléments privés avec un underscore en début de nom

Lorsque qu'une fonction, classe, méthode, module ou variable au niveau du module doit être considérée comme *privée*, préfixez son nom avec un underscore. Par exemple :

- Une fonction ou variable nommée `_foo` ne devrait pas être utilisée en dehors du module dans lequel elle est déclarée.
- Une classe nommée `_Foo` ne devrait pas être utilisée en dehors du module dans lequel elle est déclarée.
- Une méthode nommée `_foo` ne devrait pas être utilisée à l'extérieur de la classe dans laquelle elle est déclarée, ou de ses sous-classes.
- Un module nommé `_foo.py` ne devrait pas être importé directement sauf par ses modules frères ou son paquet parent direct (bien que voir [les recommandations sur les imports de commodité](https://www.notion.so/Python-b19864de278f4174a14dafcd429d128e?pvs=21) pour quelques restrictions sur ce point).

## Éviter les collisions de noms avec un underscore en fin de nom

Parfois, nous voulons vraiment utiliser un nom de variable déjà pris par un mot-clé intégré ou une bibliothèque importée.

Un exemple est le mot "property", qui peut signifier au moins deux choses :

- Une instance de la classe `Property` représentant une propriété immobilière dans Amarena (Cosmo ou Dommarket…).
- [Une propriété Python](https://docs.python.org/3/library/functions.html#property), avec le décorateur `@property` qui prend souvent la place de la plupart des espaces de noms.

Un underscore en fin de nom permet d'éviter la collision :

```python
property_ = account.default_current_property()
if not property_:
    raise payments_comms.UnableToNotifyCustomer("No property found for account")
```

```python
for transaction_ in invoice_queries.transactions(invoice):
    # Nous n'avons besoin d'enregistrer que les lignes de TVA pour les frais et les crédits.
    if not isinstance(transaction_, models.BillableItem):
        continue
```

Notez que demander aux utilisateurs de la fonction d’utiliser des paramètres avec un underscore pourrait être excessif. Il est préférable de trouver un autre nom d’argument. Par exemple, au lieu de :

```python
def date_to_string(date_: Optional[date]) -> str:
	return date_.isoformat() if date_ else ""
```

privilégiez:

```python
def date_to_string(date_to_format: Optional[date]) -> str:
	return date_to_format.isoformat() if date_to_format else ""
```

## **Importations de commodité**

Un modèle utile consiste à importer les objets “publics” d’un package dans son module `__init__.py` pour simplifier le code appelant. Cependant, cela doit être fait avec précaution - voici quelques lignes directrices :

### Établir un chemin d’importation canonique en préfixant les noms de modules privés par des underscores

Un des dangers d’une importation de commodité est qu’elle peut présenter deux façons différentes d’accéder à un objet, par exemple : `mypackage.something` versus `mypackage.foo.something`.

Pour éviter cela, préfixez les modules accessibles via une importation de commodité par un underscore, afin d’indiquer qu’ils sont *privés* et ne doivent pas être importés directement par des appels externes au package parent, par exemple :

```
mypackage/
**init**.py  # Public API
_foo.py
_bar.py
```

### **N’utilisez pas d’importations de commodité dans des packages avec des modules enfants publics**

Évitez d’utiliser des importations de commodité dans le fichier `__init__.py` de tout package contenant des modules ou sous-packages importables publiquement (c’est-à-dire ceux qui ne sont pas préfixés par un underscore). Cela entraînerait des importations inutiles lorsque les modules enfants publics sont importés, ce qui augmenterait les temps de démarrage et le risque de problèmes d’importations circulaires.

Par exemple, ne faites pas cela :

```
mypackage/
**init**.py  # imports from _foo.py
_foo.py
[bar.py](http://bar.py/)
```

Cela est dû au fait que lorsque nous importons `mypackage.bar`, nous sommes obligés d’importer également depuis `_foo.py`.

### N'utilisez pas d'importations globales (wildcard imports)

N'utilisez pas d'importations globales (c'est-à-dire `from somewhere import *`), même si chaque module importé spécifie une variable `__all__`.

Au lieu de cela :

```python
# hallandoates/__init__.py
from ._problems import *
from ._features import *
```

privilégiez ceci :

```python
# hallandoates/__init__.py
from ._problems import ICantGoForThat, NoCanDo
from ._features import man_eater, rich_girl, shes_gone
```

Pourquoi ?

- Les importations globales peuvent compliquer la tâche des mainteneurs pour retrouver où se situe la fonctionnalité.
- Les importations globales peuvent perturber les outils d'analyse statique comme mypy.
- Si les sous-modules ne spécifient pas de variable `__all__`, un grand nombre d'objets peuvent être importés involontairement dans le module `__init__.py`, entraînant un risque de collisions de noms.

Fondamentalement, il est préférable d'être explicite (même si c'est plus verbeux).

### N'exposez pas de modules en tant qu'objets publics dans `__init__.py`

Si la structure de votre package ressemble à ceci :

```
foo/
    bar/
        __init__.py
        bar.py
        qux.py
```

ne faites pas ceci :

```
# foo/bar/__init__.py
import bar, qux
```

où les modules `bar` et `qux` sont importés.

Il est préférable que les appelants importent les modules en utilisant leur chemin explicite plutôt que ce genre de raccourci.

## Logique applicative dans la couche d'interface

Le code de l'interface, comme les modules de vue et les classes de commandes de gestion, ne doit contenir aucune logique applicative. Toute la logique doit être extraite dans d'autres modules afin que d'autres "interfaces" puissent l'appeler si nécessaire.

Le rôle des couches d'interface est simplement de traduire les requêtes de la couche de transport (comme les requêtes HTTP) en requêtes de domaine. De même, traduire les réponses du domaine en réponses de transport (par exemple, convertir une exception d'application en une réponse d'erreur HTTP).

Un exercice de réflexion utile lors de l'ajout de code à une vue est d'imaginer la nécessité d'exposer la même fonctionnalité via une API REST ou une commande de gestion. Y aurait-il quelque chose à dupliquer depuis le code de la vue ? Si c'est le cas, cela signifie qu'il y a de la logique dans la couche de vue qui doit être extraite.

## Capture des exceptions

N'utilisez pas de clauses `except:` vides ; spécifiez toujours les types d'exceptions à intercepter.

Ne capturez jamais
[`BaseException`](https://docs.python.org/3.10/library/exceptions.html#BaseException)
(car cela peut bloquer les interruptions clavier et les sorties système).

De plus, ne capturez le type
[`Exception`](https://docs.python.org/3.10/library/exceptions.html#Exception)
que dans les cas suivants :

1. **Si vous relancez l'exception.** Cela est approprié lorsque vous souhaitez
journaliser l'exception (normalement avec Sentry) mais permettre à un niveau
supérieur de la chaîne d'appels de la gérer.
    
    ```python
    def do_the_thing():
        try:
            do_the_subthing()
        except Exception:
            # Ceci est inattendu, nous allons donc l'enregistrer dans Sentry.
            logger.exception("Impossible d'effectuer le sous-traitement")
    
            # Relance l'exception pour qu'un niveau supérieur dans la chaîne d'appels
            # puisse la gérer.
            raise
    ```
    
2. **Si vous relancez une exception différente.** Cela est approprié si vous
souhaitez vous assurer que toutes les erreurs d'un composant sont converties en une exception de type `UnableTo` afin que les appelants n'aient pas à se soucier d'autres types d'exceptions. Puisque nous avons une [convention pour distinguer entre les exceptions anticipées et non anticipées](https://github.com/octoenergy/coding-conventions/blob/master/conventions/application.md#distinguish-between-anticipated-and-unanticipated-exceptions),
cela indiquerait normalement qu'un événement inattendu s'est produit dans votre composant, et il devrait être enregistré dans Sentry pour enquête.
    
    ```python
    def do_the_thing():
        try:
            do_the_subthing()
        except Exception as e:
            # Ceci est inattendu, nous allons donc l'enregistrer dans Sentry.
            logger.exception("Impossible d'effectuer le sous-traitement")
    
            # Convertir en une exception spécifique pour que les appelants de cette fonction
            # n'aient pas à se soucier de capturer Exception.
            raise UnableToDoTheThing(...) from e
    ```
    
    N'oubliez pas de chaîner les exceptions (en utilisant `raise ... from ...`) afin qu'il soit clair qu'une exception en a entraîné une autre. Cela peut être considéré comme un "point d'isolation".
    
3. **Si vous souhaitez offrir une meilleure expérience à l'utilisateur final que le gestionnaire d'exception par défaut.** Par exemple, il est souvent pertinent de capturer `Exception` dans des vues HTTP pour afficher un message d'erreur plus explicite à l'utilisateur (plutôt que "Erreur serveur interne"). Dans ce cas, l'exception doit toujours être enregistrée dans Sentry pour une enquête approfondie. 

Par exemple :

```python
class MyView(generic.FormView):
    def form_valid(self, form):
        try:
            usecase.perform_action()
        except Exception:
            # Ceci est inattendu, nous allons donc l'enregistrer dans Sentry...
            logger.exception("Impossible d'effectuer l'action")

            # ...et afficher un message convivial à l'utilisateur final.
            msg = (
                "Un problème est survenu lors du traitement de votre soumission. "
                "Nous allons examiner cela."
            )
            form.add_error(None, msg)
            return self.form_invalid(form)
```

## Ne rien faire en silence

Évitez ce schéma :

```python
def do_something(*args, **kwargs):
    if thing_done_already():
        return
    if preconditions_not_met():
        return
    ...
```

où la fonction effectue des vérifications défensives et retourne sans rien faire si ces dernières échouent. Du point de vue de l'appelant, il est impossible de savoir si l'action a réussi ou non. Cela peut entraîner des bugs subtils.

Il est préférable d'être explicite et d'utiliser des exceptions pour indiquer qu'une action n'a pas pu être effectuée. Par exemple :

```python
def do_something(*args, **kwargs):
    if thing_done_already():
        raise ThingAlreadyDone
    if thing_not_ready():
        raise ThingNotReady
    ...
```

Laissez le code appelant décider comment gérer les cas où l'action a déjà eu lieu ou les préconditions ne sont pas remplies. En général, le code appelant est mieux placé pour décider si ne rien faire est la bonne action.

Si le succès ou l'échec de l'action n'a **vraiment** pas d'importance du point de vue de l'appelant (une action de type "fire-and-forget"), utilisez une fonction wrapper qui délègue à la fonction principale mais ignore toutes les exceptions :

```python
def do_something(*args, **kwargs):
    try:
        _do_something(*args, **kwargs)
    except (ThingsAlreadyDone, ThingNotReady):
        # Ignorer ces cas
        pass

def _do_something(*args, **kwargs):
    if thing_done_already():
        raise ThingAlreadyDone
    if thing_not_ready():
        raise ThingNotReady
    ...
```

Cette pratique signifie utiliser de nombreuses classes d'exception personnalisées (ce qui peut effrayer certaines personnes) - mais c'est tout à fait acceptable.

## Docstrings

La première phrase de la docstring d'une fonction doit compléter cette phrase :

> Cette fonction va ...
> 

Cela aide à imposer un ton impératif.

Il est conventionnel (mais non obligatoire) de commencer les docstrings par "test" pour les fonctions prédicatives (renvoyant un booléen) et "return" pour les fonctions de requête.

De plus :

- Utilisez un saut de ligne après le `"""` initial et avant le `"""` final, et assurez-vous que la phrase se termine par un point.
- En général, préférez les annotations de type plutôt que de documenter les types des paramètres et des valeurs de retour dans la docstring, car cela permet à `mypy` de détecter les erreurs de type potentielles.
- Documentez cependant les exceptions qu'une fonction peut lever (car elles ne peuvent pas être indiquées via les annotations de type). Utilisez ce format (reconnu par PyCharm) :

```python
  """
  Faire quelque chose avec foo.

  :raises FooError: si le foo est mauvais
  """ 
```

Par exemple :

```python
def is_meal_tasty(meal: Meal) -> bool:
    """
    Tester si le repas passé est savoureux ou non.
    """
    ...
```

Référence :

[PEP 257 - Conventions des Docstrings](https://www.python.org/dev/peps/pep-0257/)

## Docstrings vs. commentaires

Il y a une différence :

- **Les docstrings** sont écrites entre des triples guillemets à l'intérieur du bloc de la fonction/classe. Elles expliquent ce que fait la fonction et sont destinées aux personnes qui veulent *utiliser* cette fonction/classe sans s'intéresser aux détails de l'implémentation.
- En revanche, **les commentaires** sont écrits `# comme ceci` et sont destinés aux personnes qui veulent comprendre l'implémentation afin de *modifier* ou *étendre* celle-ci. Ils expliquent souvent *pourquoi* quelque chose a été implémenté de cette manière.

Il est parfois pertinent d'utiliser les deux côte à côte, par exemple :

```python
def do_that_thing():
    """
    Effectuer une action et retourner un résultat.
    """
    # Cette implémentation est faite de cette façon à cause de ces raisons spécifiques.
```

Lectures complémentaires :

- [Stack Overflow: Python docstrings descriptions vs comments](http://stackoverflow.com/questions/19074745/python-docstrings-descriptions-vs-comments)

## Privilégier l'anglais américain pour nommer les éléments

Lors de la nomination d'objets comme les modules, classes, fonctions et variables, privilégiez l'anglais américain. Par exemple, utilisez `serializers.py` (orthographe américaine) au lieu de `serialisers.py` (orthographe britannique). Cela garantit que les noms dans notre code correspondent à ceux de l'écosystème Python plus large.

## Délais d'attente pour les requêtes HTTP

Utilisez la bibliothèque *requests* pour effectuer des appels HTTP.

Pensez à utiliser des classes d'assistance encapsulant *requests* comme `HTTPClient` ou `JSONClient` :

```python
import requests
class HTTPClient:
"""
A simple HTTP client that wraps around the requests library.
"""
	def __init__(self, base_url: str, timeout: int = 10):
    self.base_url = base_url
    self.timeout = timeout

	def get(self, path: str, params=None, headers=None):
    url = f"{self.base_url}{path}"
    try:
        response = requests.get(url, params=params, headers=headers, timeout=self.timeout)
        response.raise_for_status()
        return response
    except requests.exceptions.RequestException as e:
        # Handle the exception (logging, raising a custom exception, etc.)
        print(f"An error occurred: {e}")
        raise

	def post(self, path: str, data=None, json=None, headers=None):
    url = f"{self.base_url}{path}"
    try:
        response = requests.post(url, data=data, json=json, headers=headers, timeout=self.timeout)
        response.raise_for_status()
        return response
    except requests.exceptions.RequestException as e:
        print(f"An error occurred: {e}")
        raise

class JSONClient(HTTPClient):
    """
    A JSON client that extends HTTPClient, automatically handling JSON requests and responses.
    """

    def get(self, path: str, params=None, headers=None):
        headers = headers or {}
        headers["Accept"] = "application/json"
        response = super().get(path, params=params, headers=headers)
        try:
            return response.json()
        except ValueError:
            raise ValueError("Response content is not valid JSON")

    def post(self, path: str, json=None, headers=None):
        headers = headers or {}
        headers["Content-Type"] = "application/json"
        response = super().post(path, json=json, headers=headers)
        try:
            return response.json()
        except ValueError:
            raise ValueError("Response content is not valid JSON")
```

Lorsque vous communiquez avec une dépendance externe, incluez un délai d'attente à moins d'avoir une très bonne raison de ne pas le faire.

Voici un exemple pour les requêtes HTTP :

```python
requests.get(
    "<https://my-external-service/>",
    timeout=10
)
```

Si vous n'incluez pas de délai d'attente, vous risquez de laisser un utilisateur final attendre pendant une durée inacceptable, ou d'avoir un processus bloqué qui ne fait rien d'utile.

La [documentation de la bibliothèque requests](https://requests.readthedocs.io/en/master/user/quickstart/#timeouts) indique ceci à propos des délais d'attente :

> La quasi-totalité du code de production devrait utiliser ce paramètre dans la quasi-totalité des requêtes. Ne pas le faire peut provoquer une suspension indéfinie de votre programme.
> 

## Utilisez des types immuables lorsque la modification n'est pas nécessaire

Si vous ne prévoyez pas que vos données soient modifiées, envisagez de les rendre [immuables](https://fr.wikipedia.org/wiki/Objet_immuable).

Par exemple, cela pourrait signifier :

- Au lieu de `@attrs.define`, utilisez `@attrs.frozen`.
- Au lieu de `set`, utilisez `frozenset`.
- Au lieu de `list[object]`, utilisez `tuple[object, ...]` ou
`collections.abc.Sequence[object]`.

En réduisant la possibilité de modification des données, cette approche peut :

- Rendre le code plus facile à comprendre pour les développeurs.
- Permettre à `mypy` de supposer que les données ne changent pas, et ainsi mieux
gérer le polymorphisme.
([Les collections immuables sont covariantes](https://mypy.readthedocs.io/en/stable/generics.html#variance-of-generic-types), alors que la plupart des conteneurs mutables sont invariants.)

Les types immuables ont également l'avantage d'être [hashables](https://docs.python.org/3/glossary.html#term-hashable), ce qui permet
de les stocker dans des ensembles (`sets`) ou de les utiliser comme clés dans des dictionnaires.

### Conteneurs immuables avec des données mutables

Soyez prudents lorsque les conteneurs immuables (tuples, frozen `dataclasses`, etc.) contiennent des données mutables. Vous ne profiterez pas pleinement des avantages de l'immuabilité.
Par exemple, le conteneur externe ne sera pas "hashable" car il sera toujours
possible de modifier les données internes.

Il est recommandé d'utiliser des structures immuables [jusqu'au bout](https://fr.wikipedia.org/wiki/Tortues_tout_du_long).

Ainsi, quand vous voyez quelque chose comme ceci :

```python
@attrs.frozen
class Example:
    things: list[str]
```

Il serait plus sûr de le modifier de cette façon :

```python
@attrs.frozen
class Example:
    things: tuple[str, ...]
```

## Préférez `attrs` à `dataclasses`

Lorsque vous avez le choix entre utiliser [`attrs`](https://www.attrs.org/) et [`dataclasses`](https://docs.python.org/3/library/dataclasses.html), choisissez `attrs`.

Voici quelques avantages :

- La bibliothèque `attrs` offre un **superset** compatible de la fonctionnalité des
`dataclasses`.
    - En d'autres termes,[`attrs` propose plus de fonctionnalités](https://www.attrs.org/en/23.1.0/why.html#data-classes).
- Elle appelle `super` dans la méthode `__init__` générée : le manque de cette fonctionnalité dans `dataclasses` a déjà causé des pannes dans le passé !
- Elle utilise moins de mémoire car elle utilise [`__slots__`](https://docs.python.org/3/reference/datamodel.html#slots) par défaut.
- Elle permet une itération de développement plus rapide, car elle n'est pas liée au cycle de publication de Python.
- Notre code sera plus cohérent si nous utilisons une seule de ces deux bibliothèques très similaires.

### Utilisez la nouvelle convention de nommage d'`attrs`

Les anciennes versions de `attrs` avaient une [convention de nommage un peu enfantine, qui est maintenant dépréciée](https://www.attrs.org/en/23.1.0/names.html).

La façon la plus rapide de vérifier cela est à partir des imports. La nouvelle version
importe `attrs`, et non `attr`.

La nouvelle API ressemble à ceci :

```python
import attrs

@attrs.define  # Remarque : ceci est mutable, mais @attrs.frozen est souvent préférable.
class MyClass:
    value: int
```

L'ancienne API ressemblait à ceci :

```python
import attr

@attr.s
class MyClass:
    value: int
```

### Lectures complémentaires

- ["Pourquoi ne pas utiliser les data classes"](https://www-attrs-org.translate.goog/en/stable/why.html?_x_tr_sl=auto&_x_tr_tl=fr&_x_tr_hl=fr&_x_tr_pto=wapp#data-classes) tiré de la documentation de *attrs*.