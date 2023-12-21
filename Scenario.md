
## Scenario

Bienvenue chez Mooncard !

Moi c'est **FIRSTNAME**, je serais ton Engineering Manager durant la prochaine heure (et demi).
Mon rôle c'est de t'aiguiller et de tenter de répondre à toutes tes questions produits. J'ai un petit background technique mais je suis loin d'être un expert sur certains sujets, du coup je compte sur toi pour les décisions techs.

**Babycorn** est une application de gestion des dépenses à destination des TPE. Elle communique avec un serveur Rails via une API REST pour effectuer des opérations CRUD sur les ressources (utilisateurs et dépenses).
Le projet à starté en 2016, il évolue depuis, avec des nouvelles fonctionnalités et l'envie de le rendre plus performant !

> _Questions:_
> 1. Es-tu à l'aise avec les notions de serveur, API, REST et CRUD ?

---

### Issues

On a un petit paquet d'issues en attentes ! On commence ?!

---
**[DEV #33]**: Depuis le dernier commit, des warnings/errors TypeScript et React sont apparus, il faut faire une passe sur ces dernières et les régler rapidement.

> _Questions_

> 1. Es-tu à l'aise avec TypeScript ?

> 2. Pourquoi est-il important d'utiliser des types, et quels avantages cela apporte-t-il à la maintenance du code ?
- Les types permettent de détecter les erreurs de manière précoce lors de la phase de développement.
- Les types servent de documentation intégrée, offrant une compréhension immédiate des structures de données et des interfaces.
- Les types fournissent un support solide lors des opérations de refactoring.
- L'utilisation de types réduit considérablement les erreurs liées aux types, telles que les conversions de types incorrectes, les appels de fonction avec des paramètres incorrects, etc.

> 3. Comment gérer les erreurs potentielles liées aux types dans cette fonction `fullname`, et quelles stratégies de gestion des erreurs TypeScript recommandes-tu ?

```
const fullname = (firstname: string, lastname: string): string => {
  if (typeof firstname !== 'string' || typeof lastname !== 'string') {
    throw new Error('Les paramètres de `fullname` doivent être des strings.');
  }

  return `${firstname} ${lastname}`;
}
```
- Utilisation de types
- Vérification de types

> 4. Comment gérer le cas d'un paramètre optionnel ?

> 5. Autres ? (tests unitaires par ex)
---
**[BUG #42]**: Les utilisateurs nous signale qu'il n'est plus possible de se rendre sur la page d'édition des employés.

> _Questions_
> 1. A quoi te fait penser ce genre de bug ?
---
**[BUG #66]**: À chaque fois que l'on veut modifier un employé, on doit renseigner son nom et prénom, n'est-il pas possible de mettre les données existantes ?

> _Questions_

> 1. Fixer cette issue

> 2. Est-il possible de proposer un refacto de l'existant ? (see. `defaultValues`` async)

```
const { register, handleSubmit } = useForm({
  defaultValues: async () => fetchUser(id)
})
```

> 3. Est-ce que la donnée reçu par l'API te semble bien formatée ?
- L'API retourne un tableau de données (Array) JSON à la place d'un élément:
```
- [{ firstname: "John", lastname: "Doe", email: "john.doe@mooncard.co" }]
+ { firstname: "John", lastname: "Doe", email: "john.doe@mooncard.co" }
```
---
**[BUG #735]**: L'update d'utilisateur ne semble pas fonctionner, rien n'est mis à jour, pourtant on a bien un message de succès.

> _Questions_

> 1. Fixer cette issue
- `POST` instead of `PUT` in `updateUser`
- Error not handled properly (`.catch`)
- `updateUser` doesn't return a promise
---
**[FEAT #976]**: Checkbox styled

> 1. TODO
> 2. Compatible Firefox, Chromium...
---
**[FEAT #1006]**: La page de gestion des dépenses doit être migré sur le front React.

> 1. TODO
> 2. Au vu de la code base, qu'est-ce que tu voudrais/pourrais mettre en place ?
---
