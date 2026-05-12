# Django

---

- [`CharField` choices](Django%208771b0768e12439a80c602ccd87b4452.md)
- [Conventions de nommage des classes](Django%208771b0768e12439a80c602ccd87b4452.md)
- [Conventions de nommage des champs de modèle](Django%208771b0768e12439a80c602ccd87b4452.md)
- [Conventions de nommage des méthodes de modèle](Django%208771b0768e12439a80c602ccd87b4452.md)
- [Encapsuler la mutation du modèle](Django%208771b0768e12439a80c602ccd87b4452.md)
- [Regrouper les méthodes et propriétés sur les modèles](Django%208771b0768e12439a80c602ccd87b4452.md)
- [Créer des méthodes de filtre sur les querysets, pas sur les managers](Django%208771b0768e12439a80c602ccd87b4452.md)
- [Utiliser `.get` lorsqu’on attend exactement un résultat](Django%208771b0768e12439a80c602ccd87b4452.md)
- [Ne pas ajouter d'ordre implicite aux modèles](Django%208771b0768e12439a80c602ccd87b4452.md)
- [Ne pas se fier à l'ordre implicite des résultats de requête](Django%208771b0768e12439a80c602ccd87b4452.md)
- [Ne pas utiliser les champs d'audit pour la logique d'application](Django%208771b0768e12439a80c602ccd87b4452.md)
- [S'assurer que `updated_at` est défini lors de l'appel à `QuerySet.update`](Django%208771b0768e12439a80c602ccd87b4452.md)
- [Soyez prudent avec les méthodes de modèle `@property`](Django%208771b0768e12439a80c602ccd87b4452.md)
- [S'assurer que `__str__` est unique](Django%208771b0768e12439a80c602ccd87b4452.md)
- [Messages flash](Django%208771b0768e12439a80c602ccd87b4452.md)
- [Éviter les formulaires basés sur les modèles](Django%208771b0768e12439a80c602ccd87b4452.md)
- [Éviter les validateurs de champ](Django%208771b0768e12439a80c602ccd87b4452.md)
- [Éviter plusieurs appels au domaine depuis un composant d'interface](Django%208771b0768e12439a80c602ccd87b4452.md)
- [Vérifier les permissions dans la méthode dispatch](Django%208771b0768e12439a80c602ccd87b4452.md)
- [Charger les ressources dans la méthode `setup`](Django%208771b0768e12439a80c602ccd87b4452.md)
- [Sérialiseurs DRF](Django%208771b0768e12439a80c602ccd87b4452.md)
- [Gérer les erreurs de formulaire hors bande](Django%208771b0768e12439a80c602ccd87b4452.md)
- [Utiliser des contraintes de base de données pour garantir l'intégrité des données](Django%208771b0768e12439a80c602ccd87b4452.md)
- [Utiliser des convertisseurs de chemin dans les URL au lieu des expressions régulières](Django%208771b0768e12439a80c602ccd87b4452.md)

## Choix de `CharField`

Les valeurs stockées dans la base de données doivent être :

- En majuscules et séparées par des underscores.
- Préfixées par une chaîne de caractères.

Une version lisible pour l’humain devrait également être ajoutée dans les tuples fournis au champ.

```python
class ChannelChoices(choices.TextChoices):
    TELESALES = "TELESALES", "Télémarketing"
    FIELD_SALES = "FIELD_SALES", "Ventes sur le terrain"

class MyModel(models.Model):
    channel = models.CharField(max_length=128, choices=ChannelChoices.choices)

```

Les valeurs en majuscules dans la base de données sont des codes ou symboles utilisés dans la logique de l'application mais non affichés à l'utilisateur final. Les valeurs lisibles peuvent poser problème si un futur développeur modifie la version visible pour l'utilisateur.

## Conventions de nommage des classes

Lorsque nous importons des modules plutôt que des objets, le type de classe est souvent implicite grâce au module (par exemple, `forms.NewPassword`, `views.NewUser`). Cela peut sembler redondant d’ajouter un suffixe indiquant le type à l’objet. Cependant, par souci de cohérence et de lisibilité, il est préférable d’ajouter systématiquement le type de l’objet, tel que `View`, `Form`, `Serializer`, `Validator` ou `Field` au nom des classes..

Par exemple :

```python
from django.views import generic
from . import forms

class SetPasswordView(generic.FormView):
    form_class = forms.NewPasswordForm

```

est préférable à :

```python
from django.views import generic
from . import forms

class SetPassword(generic.FormView):
    form_class = forms.NewPassword

```

## Conventions de nommage des champs de modèle

Les champs de type `DateTimeField` devraient généralement avoir le suffixe `_at`. Exemple :

- `created_at`
- `sent_at`
- `period_starts_at`

Les champs de type `DateField` devraient avoir le suffixe `_date` :

- `billing_date`
- `supply_date`

Cela s'applique également aux noms de variables.

## Conventions de nommage des méthodes de modèle

- Les méthodes de requête (qui retournent une valeur) devraient être préfixées par `get_`.
- Les méthodes de modification (qui modifient des champs et appellent `save`) devraient être préfixées par `set_`.
- Préférez `latest` à `last` dans les noms de méthodes, car `latest` (dernier en date) implique un ordre chronologique, tandis que `last` (dernier) n’indique pas clairement cet ordre lorsqu’il n’est pas explicitement défini.
- Par exemple, utilisez `get_latest_payment_schedule` plutôt que `get_last_payment_schedule` pour souligner que vous parlez du dernier événement en termes de temps.
- De la même manière, préférez utiliser `earliest` (premier en date) à `first`, pour la même raison : `earliest` implique un ordre chronologique clair, contrairement à first, qui peut laisser place à des ambiguïtés sur l’ordre.

## Encapsuler la mutation du modèle

***N'écrivez jamais dans un champ de modèle et n'appelez jamais* 
*directement l***a méthode `save()` d'un modèle depuis un autre endroit que les méthodes `mutator` sur le modèle lui-même.

Il s’agit d’une convention simple et sans ambiguïté, facilement applicable au moment de la révision du code.

Cela vous permet d’encapsuler correctement vos instances de modèle et d’imposer des contraintes strictes au niveau de l’application sur les changements d’état autorisés.

Il s’ensuit que cette règle implique également :

- N'appelez jamais directement un constructeur de modèle.
- N'effectuez jamais de mises à jour ou de suppressions en masse, sauf dans les classes du gestionnaire de modèles.

Il ne s'agit pas d'écrire **`setter`**des propriétés standard pour chaque champ du modèle, mais plutôt d'écrire des méthodes qui encapsulent le point d'interaction avec la couche de base de données. Le code d'affichage peut toujours inspecter n'importe quel champ du modèle et exécuter une logique basée sur celui-ci, mais il ne doit pas *modifier* ces données directement.

Nous garantissons qu’il existe une couche à laquelle nous pouvons appliquer des contraintes d’intégrité *au niveau de l’application* qui existent en plus des contraintes d’intégrité que la base de données nous fournit.

De même, évitez d’appeler `SomeModel.objects.create` ou `SomeModel.related_objects.create` en dehors du modèle lui-même. Encapsulez ces appels dans des méthodes "factory" (méthodes de classe pour l'appel à `objects.create`).

Cette approche fournit une vue claire de toutes les mutations possibles du modèle et facilite les tests.

Cela permet d’avoir une vue d’ensemble utile du cycle de vie d’un modèle, car vous pouvez voir en un seul endroit toutes les façons dont il peut muter.

De plus, cette pratique conduit à de meilleurs tests, car elle offre une méthode simple et lisible à simuler (stub) lors des tests unitaires qui font appel à la couche modèle.

Pour aller plus loin :

•	[Django models, encapsulation and data integrity](https://www.dabapps.com/blog/django-models-and-encapsulation/), par Tom Christie.

## Regrouper les méthodes et propriétés sur les modèles

Pour maintenir des modèles bien organisés, regroupez les méthodes et propriétés selon les catégories suivantes :

- Factories
- Mutators
- Queries
- Properties

Exemple :

```python
class SomeModel(models.Model):
    name = models.CharField(max_length=255)

    # Factories
    @classmethod
    def new(cls, name):
        return cls.objects.create(name=name)

    # Mutators
    def anonymise(self):
        self.name = ""
        self.save()
    
     def set_name(self, new_name):
        self.name = new_name
        self.save()

    # Queries
    def get_num_apples(self):
        return self.fruits.filter(type="APPLE").count()

    # Properties
    @property
    def is_called_dave(self):
        return self.name.lower() == "dave"

```

## Créer des méthodes de filtre sur les querysets, pas sur les managers

Les managers et les `QuerySet` de Django sont similaires, mais leurs utilisations diffèrent. Les méthodes définies dans un manager sont accessibles uniquement via le manager (par exemple, `Article.objects`), tandis qu’une méthode dans un `QuerySet` peut être enchaînée avec d’autres opérations (`filter()`, `exclude()`, etc.). Il est donc souvent préférable de définir des méthodes sur une classe `QuerySet` personnalisée plutôt que sur un manager. Cela permet une utilisation plus flexible et des requêtes plus propres et modulaires. Plus d’infos dans la [documentation de Django](https://docs.djangoproject.com/en/stable/topics/db/managers/).

Un exemple incorrect serait :

```
>>> Article.objects.my_custom_filter().filter(is_published=True)
<QuerySet [<Article (1)>, <Article (2)>]>
>>> Article.objects.filter(is_published=True).my_custom_filter()
AttributeError: 'QuerySet' object has no attribute 'my_custom_filter'

```

Voici un exemple de création d’une classe `QuerySet` personnalisée et de son utilisation comme manager d’un modèle. Cela permet de l’appeler à la fois sur le manager et sur le `QuerySet`:

```python
class ArticleQuerySet(models.QuerySet):
    def my_custom_filter(self):
        return self.filter(headline__contains="Lennon")

ArticleManager = models.Manager.from_queryset(ArticleQuerySet)

class Article(models.Model):
    objects = ArticleManager()

```

## Utiliser `.get` lorsqu’on attend exactement un résultat

Lorsque vous attendez exactement un résultat, utilisez `.objects.get`.

Sachez que `.get` peut lever deux types d'exception : `ObjectDoesNotExist` et `MultipleObjectsReturned`. Si vous gérez l’une, gérez aussi l’autre.

N’utilisez pas `.first` sans `.order_by`, car cela pourrait retourner n'importe quel enregistrement correspondant.

Exemple incorrect :

```python
things = Thing.objects.filter(name=some_value)
if things.count() == 1:
    things.first().do_something()
```

Dans l’exemple ci-dessus, un enregistrement supplémentaire avec `name=some_value` pourrait être ajouté entre l’appel à `.count` et `.first`, provoquant une exception `MultipleObjectsReturned` qui ne serait pas gérée. De même, l’enregistrement pourrait être supprimé, entraînant le retour de `None` par `.first`, ce qui causerait une exception `AttributeError` lors de l’appel à `None.do_something`. Pour éviter ces problèmes, il est préférable d’utiliser une requête avec `get()` qui gère ces exceptions de manière plus appropriée.

Exemple correct :

```python
try:
    thing = Thing.objects.get(name=some_value)
except Thing.DoesNotExist:
    pass
except Thing.MultipleObjectsReturned:
    pass

```

Ce dernier exemple est plus efficace, avec une seule requête à la base de données.

## Éviter d’ajouter des ordres implicites aux modèles

Django permet d’ajouter un ordre implicite dans la classe `Meta` des modèles, par exemple :

```python
class SomeModel(models.Model):
    created_at = models.DateTimeField()

    class Meta:
        ordering = ["created_at"]

```

N’ajoutez pas systématiquement d’ordre implicite dans la classe `Meta` des modèles Django., car cela peut entraîner une charge inutile sur la base de données et des requêtes ordonnées sans nécessité. Les développeurs qui interrogent le modèle peuvent ne pas avoir besoin de résultats ordonnés, et ne pas se rendre compte que les résultats sont triés par défaut, sans qu’ils aient spécifié eux-mêmes cet ordre. Cela peut également poser des problèmes si les conventions d’ordonnancement changent ultérieurement, comme décrit dans la section sur les résultats de requêtes non ordonnés.

## Ne pas se fier à l'ordre implicite des résultats de requête

Si vous utilisez `.first()` ou `.last()` sur un `queryset` Django, veillez à trier explicitement avec `.order_by()`. Ne vous fiez pas au tri par défaut défini dans la classe `Meta` du modèle, car cela pourrait changer et casser vos hypothèses. 

De plus, lorsque vous triez un `queryset`, assurez-vous que les champs utilisés pour le tri sont soumis à une contrainte d’unicité. Si ce n’est pas le cas, ajoutez la clé primaire du modèle, par exemple `.order_by("date", "id")`, pour garantir un ordre cohérent.

## Ne pas utiliser les champs d'audit pour la logique d'application

l est utile d’ajouter des champs d’audit dans les modèles Django pour capturer les dates de création et de mise à jour des enregistrements, comme `created_at` et `updated_at` :

```python
class SomeModel(models.Model):
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

```

Mais ne les utilisez pas pour la logique d’application. Si vous avez besoin de la date de création d’un objet, ajoutez un champ distinct défini explicitement à la création.

Cependant, il est déconseillé d’utiliser ces champs pour la logique applicative. Voici pourquoi :

- Le temps de création d’un objet dans le monde réel peut différer de son insertion en base de données.
- Les champs `auto_now_add=True` sont difficiles à tester.
- L’explicite est préférable à l’implicite.

Ces champs doivent uniquement servir pour l’audit et le reporting.

## S'assurer que `updated_at` est défini lors de l'appel à `QuerySet.update`

Un champ `models.DateTimeField(auto_now=True)`, comme `updated_at`, ne sera pas mis à jour automatiquement lors de l'appel à `QuerySet.update` (par exemple, lors d’une mise à jour en masse).

[https://docs.djangoproject.com/en/4.1/ref/models/querysets/#django.db.models.query.QuerySet.update](https://docs.djangoproject.com/en/4.1/ref/models/querysets/#django.db.models.query.QuerySet.update)

L’appel à la méthode `update()` effectue une mise à jour directement au niveau SQL, sans appeler les méthodes `save()` des modèles ni déclencher les signaux `pre_save` ou `post_save`, qui sont normalement activés lorsqu’on utilise `Model.save()`.

Il est donc important de définir explicitement ce champ lorsque vous appelez `QuerySet.update` :

```python
Foo.objects.filter(...).update(..., updated_at=...)

```

## Soyez prudent avec les méthodes de modèle `@property`

Une méthode de propriété ne doit pas déclencher d'appel à la base de données. N’utilisez pas `@property` pour cela :

```python
@property
def num_children(self):
    return self.kids.count()

```

Utilisez plutôt une méthode.

Les méthodes de type `@property` dans un modèle Django devraient principalement dériver une nouvelle valeur à partir des champs du modèle. Un exemple fréquent est l’utilisation de prédicats, comme :

```python
@property
def is_closed(self):
return self.status == self.CLOSED
```

Si vous hésitez sur l’utilisation d’une propriété, privilégiez une méthode plutôt qu’une propriété.

Utiliser `@cached_property` uniquement pour des données qui :

•	**Sont immuables** ou **ne changent pas fréquemment** pendant la durée de vie de l’instance de l’objet.

•	**Ne nécessitent pas de mises à jour régulières** après leur première utilisation.

**Exemple approprié d’utilisation de `@cached_property` :**

Si on a une donnée comme la date de création d’un objet ou une statistique calculée à partir de données figées (comme un montant total déjà confirmé), il est logique d’utiliser le cache car cela évite de recalculer inutilement :

```python
from django.utils.functional import cached_property

class Order(models.Model):
	created_at = models.DateTimeField()

	@cached_property
	def order_age(self):
    """Calcule l'âge de la commande en jours, une donnée qui ne change pas pendant le process"""
    return (timezone.now() - self.created_at).days
```

Dans cet exemple, order_age ne va pas changer tant que l’objet Order existe dans sa forme actuelle, donc il est justifié d’utiliser `@cached_property`.

```python
from django.utils.functional import cached_property

class UserProfile(models.Model):
	user = models.OneToOneField(User, on_delete=models.CASCADE)

	@cached_property
	def default_address(self):
    """Retourne l'adresse par défaut de l'utilisateur, qui change rarement"""
    return self.user.addresses.filter(is_default=True).first()
```

**Immuabilité relative** : L’adresse par défaut d’un utilisateur ne change généralement pas pendant l’exécution d’une seule requête HTTP ou lors de la durée de vie d’une instance d’objet. Elle reste stable pendant la période où l’instance de UserProfile est utilisée, ce qui rend l’utilisation de `@cached_property` idéale dans ce cas.

**Cas où il vaut mieux éviter `@cached_property` :**

Si une méthode fait appel à une base de données ou à une donnée dynamique qui peut changer pendant l’exécution (comme le nombre de lignes dans une commande qui peut varier), il est préférable d’utiliser une méthode classique sans cache :

```python
class Order(models.Model):
	
	def lines_count(self):
	"""Retourne le nombre actuel de lignes de la commande"""
		return self.lines.count()
```

Dans ce cas, lines_count() est une donnée sujette à changement (si l’on ajoute ou supprime des lignes de commande), donc il ne faut pas la mettre en cache.

## S'assurer que `__str__` est unique

Assurez-vous que la méthode `__str__` d’un modèle identifie de manière unique l'instance. C'est important pour le débogage, car des outils comme Sentry affichent souvent `repr(instance)`.

# override repr pour le debuggage

Exemple :

```
def __str__(self):
    return f"#{self.id} ..."

```

## Messages flash

Les messages flash sont des messages temporaires affichés aux utilisateurs après une action. Ils sont généralement utilisés avec `django.contrib.messages`.

Voici quelques conseils :

- N’utilisez pas "successfully" dans les messages flash (par exemple, préférez "The thing was updated" à "The thing was updated successfully").
- Ne montrez pas d'IDs inutiles à l'utilisateur (par exemple, "Thing 1234 was updated").
- Considérez l'ajout de liens vers des ressources associées.

Exemple :

```python
msg = (
    "<h4>Titre</h4>"
    '<p>Action effectuée. Voulez-vous <a href="%s">faire la prochaine étape</a> ?</p>'
) % next_thing_url
messages.success(request, msg, extra_tags="safe")

```

## Éviter les formulaires basés sur les modèles

Les [model-forms](https://docs.djangoproject.com/fr/2.1/topics/forms/modelforms/) de Django sont utiles pour développer rapidement des projets web, mais pour un projet Django avancé (comme ceux de Amarena), ils sont à éviter sauf dans les cas très simples.

Ils combinent la logique de validation et de persistance, ce qui complique la maintenance à long terme. Dès que vous avez besoin d’ajouter des actions plus complexes qu’une simple écriture dans la base de données à la soumission d’un formulaire, les `*model forms*` ne sont plus adaptées. Une fois que vous commencez à surcharger `.save()`, vous entrez dans une spirale de maintenance complexe. Les futurs mainteneurs vous remercieront si vous veillez à ce que les formulaires se contentent de valider des dictionnaires de données, sans plus, en respectant le principe de responsabilité unique.

Utilisez plutôt des sous-classes simples de `form.Form` et la fonction `fields_for_model` de Django pour extraire les champs nécessaires du modèle. Gérez le scénario `form_valid` dans la vue avec un seul appel à la couche de domaine pour effectuer toutes les actions nécessaires.

L’un des avantages de cette approche est que vous pouvez extraire des champs de plusieurs modèles pour créer un formulaire sophistiqué, ce qui permet aux vues de rester simples et légères (il faut éviter de manipuler plusieurs formulaires dans une même vue).

Exemple :

```python
from django import forms
from myproject.someapp import models

class SampleForm(forms.Form):
    user_fields = forms.fields_for_model(models.User)
    profile_fields = forms.fields_for_model(models.Profile)

    name = user_fields["name"]
    age = profile_fields["age"]

```

Le même principe s’applique à d’autres structures ORM, comme les *serializers* des DRF (*Django Rest Framework*), qui favorisent une rapidité de développement à court terme au détriment de la structure et de la maintenabilité à long terme.

C’est une étape importante pour libérer un projet de l’emprise stricte de Django, en évoluant vers une utilisation de Django comme une bibliothèque plutôt que comme un cadre rigide.

## Éviter les validateurs de champ

Les [validateurs de champ](https://docs.djangoproject.com/fr/4.0/ref/validators/) de Django ne devraient pas être utilisés dans un projet avancé comme Amarena.

Ils donnent l'impression que la validation sera toujours exécutée, mais ce n'est pas le cas.

Exemple :

```python
from django.core import validators
from django.db import models

class SomeModel(models.Model):
    constrained_number = models.FloatField(
        default=0.5,
        validators=[
            validators.MinValueValidator(0.0),
            validators.MaxValueValidator(1.0),
        ],
    )

```

Cela semble indiquer que le champ ne peut pas accepter des valeurs inférieures à 0 ou supérieures à 1. Cependant, la validation est effectuée dans le code et non au niveau de la base de données, permettant ainsi l’enregistrement de valeurs en dehors de cette plage.

Django exécute les validateurs de champ uniquement lorsqu’on appelle `.full_clean()` sur un modèle, ce qui n’est pas automatique. La validation devrait donc être effectuée explicitement lors de la validation des entrées, tandis que les contraintes doivent assurer l’intégrité des données dans la base.

## Éviter plusieurs appels au domaine depuis un composant d'interface

Un composant d’interface, comme une classe/fonction de vue ou une tâche Celery, ne devrait faire qu’un seul appel à la couche de domaine (c’est-à-dire aux packages contenant la logique applicative).

Rappelons les étapes de ce processus :

1. Traduire les requêtes en objets de domaine (par exemple, des instances Account).
2. Appeler la couche de domaine pour obtenir des résultats ou effectuer une action.
3. Traduire toutes les valeurs retournées (ou exceptions) de la couche de domaine dans le langage de l’interface (par exemple, en une réponse `HTTP 200` pour une requête réussie ou une réponse `503` si une action a échoué). Notez que cette étape ne s’applique qu’aux composants d’interface capables de **répondre** de quelque manière que ce soit. Cela ne concerne pas les tâches Celery de type “`fire-and-forget`”, où il n’y a pas de retour de résultats ou de suivi de la réponse.

L’étape 2 impose un seul appel à la couche de domaine pour simplifier la maintenance et éviter les fuites de logique applicative.

Ainsi, évitez ce genre de code :

```python
class SomeView(generic.FormView):
    def form_valid(self, form):
        account = form.cleaned_data["account"]
        payment = form.cleaned_data["payment"]

        result = some_domain_module.do_something(account, payment)
        if result:
            some_other_domain_module.do_something_else(account)
        else:
            form.add_error(None, "Couldn't do something")
            return self.form_invalid(form)

        some_logging_module.log_event(account, payment)

        return shortcuts.redirect("success")

```

Dans l’exemple ci-dessus, la classe de vue fait plusieurs appels à la couche de domaine.

Il est préférable d’encapsuler toute la logique de domaine requise par l’interface dans un seul appel de domaine. Cela simplifie le code et maintient une séparation claire entre l’interface et la logique métier.

```python
class SomeView(generic.FormView):
    def form_valid(self, form):
        try:
            some_domain_module.do_something(
                account=form.cleaned_data["account"],
                payment=form.cleaned_data["payment"],
            )
        except some_domain_module.UnableToDoSomething as e:
            form.add_error(None, str(e))
            return self.form_invalid(form)

        return shortcuts.redirect("success")

```

Notez l’utilisation des exceptions spécifiques au domaine pour gérer les conditions d’échec.

Les tâches Celery “`fire-and-forget`” ne peuvent pas renvoyer de réponse, leur implémentation doit donc rester simple : il suffit de charger les objets de domaine appropriés et d’effectuer un seul appel à la couche de domaine. Par exemple :

```python
@app.task(queue=settings.SOME_QUEUE)
def perform_some_action(*, foo_id, bar_id, **kwargs):
	foo = Foo.objects.get(id=foo_id)
	bar = Bar.objects.get(id=bar_id)

some_domain_module.perform_action(foo, bar)
```

Cela garantit une séparation claire et un traitement efficace des exceptions.

## Vérifier les permissions dans la méthode dispatch

Lorsque vous utilisez des vues basées sur des classes, effectuez toutes les vérifications de permissions dans la méthode `dispatch` (ou `get` pour une vue en lecture seule). 

- Cette méthode doit renvoyer une instance `HttpResponse`, ce qui en fait l’endroit naturel pour renvoyer un code `403` si l’utilisateur n’a pas les permissions nécessaires.
- Elle est appelée pour **toutes** les méthodes `HTTP`, évitant ainsi des failles de sécurité.

Évitez de vérifier les permissions dans des méthodes comme `get_context_data`. Au lieu de cela, encapsulez ces vérifications dans une fonction dans la couche de domaine, puis appelez-la depuis `dispatch`.

Exemple :

```python
from django.views import generic
from django import http
from django.http import response

from project.interfaces import acl
from project.domain.frobs import checks

class ActOnFrob(generic.FormView):
    def dispatch(
        self, request: http.HttpRequest, *args, **kwargs
    ) -> response.HttpResponseBase:
        if not acl.can_user_administer_frob(request.user, self.frob):
            return http.HttpResponseForbidden("...")

        if not checks.can_frob_be_mutated(self.frob):
            return http.HttpResponseForbidden("...")

        return super().dispatch(request, *args, **kwargs)

```

## Charger les ressources dans la méthode `setup`

Lorsque vous utilisez des vues basées sur des classes, chargez les modèles dans la méthode `setup` ou `get` pour des vues en lecture seule. Cette méthode est exécutée avant le dispatch. Cela permet d’utiliser les objets récupérés dans les autres méthodes de la vue.

Exemple :

```python
from django.views import generic
from django import shortcuts, http

from project.data import models

class ActOnFrob(generic.FormView):
    def setup(self, request: http.HttpRequest, *args, **kwargs) -> None:
        super().setup(request, *args, **kwargs)

        self.frob = shortcuts.get_object_or_404(models.Frob, id=kwargs["id"])

```

## Sérialiseurs DRF

Les sérialiseurs fournis par Django-REST-Framework sont utiles, non seulement pour écrire des API REST. Ils peuvent être utilisés partout où vous souhaitez nettoyer et valider un dictionnaire de données imbriqué. Voici quelques conventions pour écrire des sérialiseurs efficaces.

Soyez permissif dans ce que vous acceptez en entrée.

- Permettez aux champs optionnels d’être omis du payload, ou d’avoir `null` ou `""` comme valeur.
- Convertissez les entrées dans des formes normales (par exemple en supprimant les espaces blancs ou en mettant en majuscules).

En revanche, soyez conservateur dans ce qui est retourné dans le dictionnaire `validated_data`. Assurez-vous que `validated_data` ait une structure de données cohérente, peu importe les entrées valides. Ne faites pas en sorte que le code appelant doive s’inquiéter de savoir si une clé particulière existe ou non dans le dictionnaire.

Concrètement, cela signifie :

- Les champs optionnels pour lesquels `None` n’est pas une valeur valide doivent avoir une valeur par défaut définie dans la déclaration du serializer field.
- Si des champs optionnels basés sur des chaînes de caractères ont `allow_null=True`, convertissez toute valeur None en valeur par défaut du champ.

À cette fin, utilisez ce morceau de code à la fin de votre méthode validate pour vous assurer qu’il ne manque aucune clé dans le dictionnaire `validated_data` et que `None` n’est inclus comme valeur dans `validated_data` que lorsque c’est la valeur par défaut du champ.

```python
def validate(self, data):
    for field_name, field in self.fields.items():
        if field_name not in data:
            data[field_name] = field.initial
        elif data[field_name] is None and data[field_name] != field.initial:
            data[field_name] = field.initial

    return data

```

Assurez-vous que les messages d’erreur de validation se terminent par un point.

## Gérer les erreurs de formulaire hors bande

Dans une `FormView`, il arrive parfois qu’une erreur survienne **après** la validation initiale du payload. Par exemple, l’API d’un prestataire de paiement peut renvoyer une erreur lors de l’enregistrement d’une nouvelle carte bancaire, même si les informations soumises semblaient valides. Pour gérer ce genre de situation dans une sous-classe de FormView, utilisez le modèle suivant :

```python
from django.views import generic
from . import forms

class CreateSomethingView(generic.FormView):
    form_class = forms.Something

    ...

    def form_valid(self, form):
        try:
            # Essayer de créer quelque chose en utilisant le domaine
            thing = domain.create_a_thing(
                foo=form.cleaned_data['foo'],
                bar=form.cleaned_data['bar'],
            )
        except domain.UnableToCreateThing as e:
            # Gérer les exceptions *anticipées* ; des erreurs que nous connaissons 
            # et que nous ne pouvons pas éviter (par exemple des erreurs du fournisseur).
            # Ici, on suppose que le message de l'exception est adapté aux utilisateurs finaux,
            # mais souvent il nécessite quelques ajustements.
            form.add_error(None, str(e))
            return self.form_invalid(form)
        except Exception as e:
            # Gestion optionnelle des erreurs *inattendues*. Dans ce cas, nous voulons envoyer
            # les détails de l'erreur à Sentry pour pouvoir les analyser et les corriger.
            # Cela est optionnel car nous pourrions laisser l'exception remonter et générer
            # une réponse 500 que Sentry capturerait automatiquement. Mais c'est plus agréable 
            # pour l'utilisateur de lui afficher un message personnalisé plutôt qu'une erreur 500 générique.

            # S'assurer que votre logger a un gestionnaire Raven pour que l'exception soit envoyée à Sentry.
            logger.exception("Impossible de créer l'élément")

            # Selon le contexte, il peut ne pas être approprié de montrer le message d'erreur exact à l'utilisateur final.
            # Si possible, offrez une suggestion sur ce que l'utilisateur doit faire ensuite (par exemple, contacter le support,
            # réessayer, etc.). Assurez-vous que le ton est adapté.
            msg = (
                "Désolé, une erreur imprévue est survenue lors de la création de l'élément. "
                "Message d'erreur : %s"
            ) % e
            form.add_error(None, msg)
            return self.form_invalid(form)
        else:
            # Gestion de la création réussie...
            messages.success(self.request, "Élément créé avec succès !")
            return http.HttpResponseRedirect(...)

```

## Utiliser des contraintes de base de données pour garantir l'intégrité des données

Ne vous fiez pas à l’application Python pour garantir l’intégrité des données. Utilisez plutôt des contraintes au niveau de la base de données pour éviter le stockage de données corrompues.

Les validations au niveau de l’application, destinées à améliorer l’expérience utilisateur (comme la validation des formulaires), sont acceptables tant qu’elles ne sont pas utilisées comme substituts à l’intégrité des données, mais comme un complément.

Certaines méthodes de QuerySet de Django, telles que `bulk_update()`, `bulk_create()` et `update()`, ne déclenchent pas l’appel de la méthode `save()` du modèle. Si la logique de validation d’un modèle réside dans `save()`, cela expose à des risques d’incohérences dans les données.

Les mêmes risques s’appliquent aux fonctions qui encapsulent les mutations de modèle et à d’autres validateurs de champs au niveau de l’application.

Lorsque vous voulez garantir l’intégrité des données, évitez de faire cela :

```python
def save(self, *args, **kwargs) -> None:
	if self.field_a is None and self.field_b is None:
		raise exceptions.ValidationError(
			"Au moins un des champs field_a ou field_b doit avoir une valeur."
		)
	return super().save(*args, **kwargs
```

**À la place, assurez cette validation au niveau de la base de données**. Par exemple, utilisez une contrainte `CheckConstraint` dans la classe Meta du modèle pour empêcher l’insertion de données incohérentes.

Voici comment procéder :

```python
class MyModel(models.Model):
    # Champs du modèle...

    class Meta:
        constraints = [
            models.CheckConstraint(
                check=~Q(field_a__isnull=True, field_b__isnull=True),
                name="au_moins_un_field_a_ou_field_b_non_nul",
            )
        ]

```

**Pourquoi privilégier les contraintes de base de données ?**

1.	**Cohérence des données** : La base de données garantit qu’aucune donnée corrompue ou incohérente ne peut être insérée, même si certaines validations au niveau de l’application sont contournées.

2.	**Performances** : Les validations au niveau de la base de données sont souvent plus performantes que celles faites en Python, surtout sur de grands volumes de données.

3.	**Fiabilité** : Les méthodes comme bulk_update() ou bulk_create() ne déclenchent pas la logique de save(), donc les validations que vous pourriez avoir dans cette méthode ne seraient pas appliquées.

## Utiliser des convertisseurs de chemin dans les URL au lieu des expressions régulières

Préférez les convertisseurs de chemin Django aux anciennes URL basées sur des expressions régulières

```python
from django.urls import path

path('<int:pk>/', view_name, name='example')

```

Le format est <`nom-du-convertisseur:nom_variable>`, où nom_variable est ce qui sera passé aux arguments de la vue (`kwargs`). Vous pouvez aussi simplement utiliser `<nom_variable>`, ce qui correspond à n’importe quelle chaîne (excluant les barres obliques).

Les convertisseurs de chemin définissent des expressions régulières, puis convertissent la variable capturée en un objet Python. Par exemple, `<int:pk>` passera un entier aux arguments de la vue, tandis que l’ancienne syntaxe `(?P<pk>\d+)` passe une chaîne de caractères.

De nouveaux convertisseurs de chemin peuvent être créés conformément à la documentation de Django. 

Il est également nécessaire de **register** le convertisseur de chemin pour le site sur lequel vous souhaitez l’utiliser. Cela doit être fait en définissant une fonction register dans un fichier `path_converters.py`, puis en l’appelant depuis le fichier `urls.py` de base. 

**Exemple de convertisseur personnalisé**

Si vous voulez créer un convertisseur personnalisé pour, par exemple, des chaînes hexadécimales, cela ressemblerait à ceci :

```python
from django.urls import register_converter

class HexConverter:
	regex = '[0-9a-fA-F]+'
	def to_python(self, value):
    return int(value, 16)

	def to_url(self, value):
    return '%x' % value
#Enregistrer le convertisseur personnalisé
register_converter(HexConverter, 'hex')
```

---

Dans cet exemple, un convertisseur personnalisé hex est créé pour convertir les valeurs hexadécimales dans les URLs. Il est ensuite enregistré avec la fonction register_converter, et peut être utilisé dans vos routes URL comme suit :

```python
from django.urls import path
from . import views
urlpatterns = [
path('object/hex:object_id/', views.object_view, name='object_view'),
]
```

**Pourquoi utiliser les convertisseurs de chemin ?**

1.	**Lisibilité et simplicité** : Ils permettent d’écrire des URLs plus lisibles, évitant des expressions régulières complexes.

2.	**Conversion automatique** : Ils convertissent automatiquement les variables capturées en objets Python avant qu’ils ne soient transmis à la vue.

3.	**Flexibilité** : Vous pouvez définir vos propres convertisseurs pour des cas spécifiques, comme des types de données personnalisés ou des formats d’URL.