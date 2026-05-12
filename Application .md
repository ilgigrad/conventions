# Application

# Application

- [Publication d'événements](Application%20995bef6398ac4437917f23f7f57dd9b7.md)
- [Journalisation des exceptions](Application%20995bef6398ac4437917f23f7f57dd9b7.md)
- [Distinguer entre exceptions anticipées et non anticipées](Application%20995bef6398ac4437917f23f7f57dd9b7.md)
- [Importation d'exceptions](Application%20995bef6398ac4437917f23f7f57dd9b7.md)
- [Tâches Celery](Application%20995bef6398ac4437917f23f7f57dd9b7.md)
- [Fonctions à arguments nommés uniquement](Application%20995bef6398ac4437917f23f7f57dd9b7.md)
- [Minimiser les appels à l'horloge système](Application%20995bef6398ac4437917f23f7f57dd9b7.md)
- [Modélisation des périodes de temps](Application%20995bef6398ac4437917f23f7f57dd9b7.md)

## Publication d'événements

Lors de la publication d'événements applicatifs, les `params` doivent contenir des éléments connus *avant* l'événement, tandis que `meta` doit contenir des informations connues *après* l'événement ainsi que des champs contextuels généraux qui ne sont pas directement liés à l'événement (comme l'agent utilisateur d'une requête).

Exemple :

```python
result = do_something(foo, bar)

events.publish(
    event=events.types.SOMETHING_WAS_DONE,
    params={
        "foo": foo,
        "bar": bar,
    },
    meta={"result": result},
)

```

Il est préférable de passer les ID des instances de modèle plutôt que les instances elles-mêmes. Par exemple, préférez `params={'bill_id': bill.id}` à `params={'bill': bill}`.

En outre, appelez `.isoformat()` sur toutes les dates ou heures afin de générer une chaîne plus utile.

Il est recommandé d'utiliser la convention de nommage basée sur la [notation inversée du nom de domaine](https://en.wikipedia.org/wiki/Reverse_domain_name_notation) pour les constantes des types d'événements. Cela facilite l'exécution de requêtes dans une plateforme de journalisation.

Exemple :

```python
COMMS_MESSAGE_SEND_SUCCESS = "comms.message.send-success"
COMMS_MESSAGE_SEND_ERROR = "comms.message.send-error"
```

Ce qui permet ensuite de réaliser facilement les requêtes suivantes :

```python
# Événements de message envoyés avec succès uniquement
json.event:"comms.message.send-success"

# Événements d'échec d'envoi de message uniquement
json.event:"comms.message.send-error"

# Tous les événements d'envoi de message (i.e. succès et échec)
json.event:"comms.message.send-*"
```

## Journalisation des exceptions

Utilisez `logger.exception` dans les blocs `except`, mais passez un message utile - ne vous contentez pas de transmettre le message de l'exception capturée. N'incluez même pas le message de l'exception formatée dans le message journalisé - Sentry récupérera automatiquement l'exception originale.

Cela permet à Sentry de regrouper les erreurs journalisées plutôt que de traiter chaque exception comme une nouvelle erreur. 

Consultez la [documentation de Sentry](https://docs.sentry.io/clients/python/integrations/logging/#usage) pour plus d'informations.

Ne faites pas ceci :

```python
try:
    do_something()
except UnableToDoSomething as e:
    logger.exception(str(e))
```

ou ceci :

```python
try:
    do_something()
except UnableToDoSomething as e:
    logger.exception("Unable to do something: %s" % e)
```

À la place, faites ceci :

```python
try:
    do_something()
except UnableToDoSomething:
    logger.exception("Unable to do something")
```

Si vous devez formater des données dans le message, n'utilisez pas l'opérateur `%`. Utilisez plutôt le passage des paramètres comme arguments :
[https://docs.sentry.io/clients/python/integrations/logging/#usage](https://docs.sentry.io/clients/python/integrations/logging/#usage)

```python
try:
    do_something(arg=x)
except UnableToDoSomething:
    logger.exception("Unable to do something with arg %s", x)
```

## Distinguer entre exceptions anticipées et non anticipées

Lorsque vous appelez des fonctions susceptibles de lever des exceptions, assurez-vous de bien distinguer les exceptions *anticipées* des exceptions *non anticipées*. Il est généralement judicieux d'utiliser des classes d'exceptions distinctes pour les exceptions anticipées et de journaliser toute autre exception dans Sentry :

Par exemple :

```python
try:
    some_usecase.do_something()
except some_usecase.UnableToDoSomething:
    # Nous sommes conscients de cette condition d'échec. Aucun changement de code n'est requis, donc
    # nous ne journalisons pas l'erreur dans Sentry.
    pass
except Exception:
    # Ceci est *non anticipé*, donc nous journalisons l'exception dans Sentry car un changement de
    # code est requis pour mieux gérer cette situation.
    logger.exception("Unable to do something")
```

La règle générale est que tout ce qui est journalisé dans Sentry nécessite un changement de code pour être corrigé. Si rien ne peut être fait (par exemple, un délai d'expiration d'un fournisseur), publiez un événement d'application à la place.

## Importation des exceptions

Assurez-vous que les classes d'exception sont importables depuis le même emplacement que les fonctionnalités qui les lèvent.

Par exemple, préférez ceci :

```python
from amarena.domain import operations

try:
    operations.do_the_thing()
except operations.UnableToDoTheThing as e:
    ...
```

où l'exception `UnableToDoTheThing` est importable depuis le module `operations`, tout comme la fonction `do_the_thing` qui peut la lever.

Cela est plus simple (i.e. moins d'importations) et plus lisible que lorsque la classe d'exception se trouve ailleurs :

```python
from amarena.domain import operations
from amarena.somewhere.other import exceptions

try:
    operations.do_the_thing()
except exceptions.UnableToDoTheThing as e:
    ...
```

En général, soyez prudent avec la réutilisation du même type d'exception pour différents cas d'utilisation ; cela peut entraîner des ambiguïtés et des bogues. De plus, il est rarement pertinent d'avoir des modules `exceptions.py` contenant des classes d'exceptions utilisées à plusieurs endroits. De manière générale, il est préférable de définir les types d'exceptions dans le même module que celui où elles sont levées.

## Tâches Celery

Il est nécessaire d'être prudent lors de la modification des signatures de tâches Celery, car les éditeurs et les consommateurs sont déployés à des moments différents. Il est important que les modifications apportées à la manière dont un événement est publié ne provoquent pas de plantage des consommateurs.

Pour se protéger contre cela, les tâches Celery doivent être définies comme suit :

```python
@app.task(queue=settings.MY_QUEUE)
def my_task(*, foo, bar, **kwargs):
    ...
```

et appelées comme suit :

```python
my_task.apply_async(foo=1, bar=2)
```

Points importants à noter :

1. La tâche est déclarée avec une file d'attente spécifique. Il est plus facile de résoudre les problèmes liés aux files d'attente si les tâches sont catégorisées de cette manière. Notez que la file d'attente est spécifiée lors de la déclaration de la tâche, et non lors de son déclenchement, car nous voulons que chaque tâche spécifique soit ajoutée à la même file.
2. La tâche est appelée en utilisant des `kwargs`, et non des `args` - et la déclaration de la tâche utilise un`*`en tête pour l'imposer.
3. La signature de la tâche se termine par `*kwargs` pour capturer tout argument supplémentaire. Cela simplifie l'ajout futur d'arguments, car les anciens travailleurs peuvent encore gérer les nouvelles tâches sans planter.

Ces étapes apportent une certaine robustesse aux changements de signature, mais elles ne sont pas infaillibles.

Pour les tâches fréquemment appelées (qui peuvent être en cours pendant un déploiement), une approche en deux phases est requise (similaire à la façon dont les migrations de bases de données incompatibles sont traitées).

1. La fonction de consommation doit d'abord être mise à jour pour gérer à la fois l'ancienne et la nouvelle manière de l'appeler (cela peut consister à renvoyer de nouveaux charges utiles à la file d'attente si elles ne peuvent pas être traitées). Cela doit ensuite être déployé.
2. Ensuite, l'éditeur et le consommateur peuvent être modifiés pour utiliser les nouveaux arguments d'appel. Lors de ce déploiement, les anciens consommateurs devraient gérer tous les événements publiés de manière fluide avant d'être terminés.

## Fonctions avec des arguments uniquement par mots-clés

Python 3 prend en charge les arguments uniquement par mots-clés où les appelants d'une fonction doivent passer des `kwargs` (les arguments positionnels entraînent une `TypeError`). Syntaxe :

```python
def f(*, name, age):
    ...
```

En général, il est préférable d'appeler des fonctions avec des `kwargs` lorsqu'il n'est pas immédiatement évident ce que sont les arguments positionnels (c'est-à-dire la plupart du temps). Cela améliore la lisibilité et facilite la rédaction de tests pour les collaborateurs (par exemple, en utilisant `collaborator.assert_called_with(...)`).

De plus, utilisez *toujours* des arguments uniquement par mots-clés pour les fonctions du domaine "public" (c'est-à-dire celles qui sont appelées depuis la couche d'interface ou depuis des packages au sein de la couche de domaine).

## Minimiser les appels à l'horloge système

Évitez d'appeler l'horloge système dans la couche de domaine de l'application, c'est-à-dire les appels à `localtime.now()`, `localtime.today()` etc. Considérez ces appels comme des appels réseau ou des appels à la base de données.

À la place, privilégiez le calcul des dates ou des heures pertinentes dans la couche d'interface et transmettez-les ensuite. Cela ne sera pas toujours possible, mais souvent oui.

Pourquoi ?

1. Cela rend les tests plus simples, car vous n'avez pas besoin de simuler un appel système. Vos fonctions seront plus pures avec des entrées et des sorties contrôlées.
2. Cela évite également les problèmes où les tâches Celery sont publiées un jour mais exécutées un autre. Cela supprime une hypothèse du code.

Évitez le modèle qui utilise une valeur par défaut de `None` pour un paramètre date/datetime, puis appelle l'horloge système pour la remplir si aucune valeur n'est explicitement passée. Au lieu de cela :

```python
def some_function(*, base_date=None):
    if base_date is None:
        base_date = datetime.date.today()
    ...
```

préférez une version plus explicite :

```python
def some_function(*, base_date):
```

ce qui oblige les appelants à calculer la date qu'ils souhaitent utiliser pour la fonction. Comme suggéré plus haut, ces appels à l'horloge système devraient être réservés à la couche d'interface de votre application, et la valeur transmise ensuite dans les couches de logique métier/domaine.

## Modélisation des périodes de temps

Il est courant que les objets de domaine modélisent une période définissant quand un objet est "actif" ou "valide". Lorsqu'il s'agit de ce défi, préférez utiliser des champs *datetime* où la borne supérieure est nullable et exclusive. Par exemple :

```python
class SomeModel(models.Model):
    ...
    active_from = models.DateTimeField()
    active_to = models.DateTimeField(null=True)
```

Évitez spécifiquement d'utiliser des champs `datetime.date`, car ils sont plus sujets aux erreurs en raison de la conversion implicite des datetimes et des complications dues aux changements d'heure (heure d'été/heure d'hiver).

De plus, que vous utilisiez des `date`s ou des `datetime`s, permettre à la borne supérieure d'être exclusive permet de modéliser des périodes de longueur zéro, ce qui est souvent nécessaire (même si cela ne semble pas évident au départ).

Ne suivez pas cette règle de manière dogmatique : il y aura des cas où le concept de domaine approprié sera une date plutôt qu'un datetime, mais en général, préférez modéliser avec des datetimes.