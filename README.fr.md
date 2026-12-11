[English](./) · **Français**

---

Tu poses une question. Ton agent répond *« Excellente question ! Je serais ravi de t'aider »*, reformule ta demande, annonce ce qu'il va faire, le fait, résume le tout, puis te demande si tu as d'autres questions.

**fluff-be-gone** garde la réponse et jette le reste.

## Pourquoi pas le style « homme des cavernes » ?

Les skills télégraphiques économisent des tokens en supprimant les articles et en écrivant par fragments. Ça marche, mais tu te retrouves à déchiffrer `Inline obj prop → new ref → re-render` à 2 h du matin.

fluff-be-gone coupe les **phrases inutiles entières**, pas la grammaire. Les réponses sont courtes et restent faciles à lire.

|  | Agent par défaut | Style caveman | **fluff-be-gone** |
|---|---|---|---|
| Formules d'intro et de fin | oui | non | **non** |
| Phrases complètes | oui | non | **oui** |
| La réponse arrive en premier | parfois | oui | **oui** |
| Lisible par un débutant | oui | pas vraiment | **oui** |
| Mots dans l'exemple ci-dessous | 35 | non mesuré | **24** |

## Avant / après

<table>
<tr><th>Avant</th><th>Après (<code>full</code>)</th></tr>
<tr>
<td>

Absolument ! Je comprends tout à fait ton besoin. En fait, pour centrer un élément en CSS, il suffit tout simplement de passer son parent en flexbox. N'hésite pas si tu as d'autres questions !

</td>
<td>

```css
.parent { display: flex; justify-content: center; align-items: center; }
```

Pour centrer aussi à la verticale, donne une hauteur au parent, par exemple `min-height: 100vh`.

</td>
</tr>
</table>

<details>
<summary><b>La seule règle derrière tout ça</b></summary>

<br>

Pour chaque phrase, l'agent se demande :

> *Si je la supprime, le lecteur perd-il un fait, une décision, un avertissement ou une prochaine étape ?*

Si la réponse est non, la phrase part.

</details>

## L'obtenir

**Claude Code** : ce dépôt est aussi une marketplace de plugins. Ajoute `pixel-noir/fluff-be-gone` depuis le menu des plugins, puis active **fluff-be-gone**.

**Autres agents** qui chargent des fichiers de skill : copie le dossier `skills/fluff-be-gone` dans le dossier de skills de ton agent.

## Utilisation

Dis `sans blabla`, `droit au but`, `va à l'essentiel` ou `fluff-be-gone`. Les déclencheurs anglais (`no fluff`, `be concise`) marchent aussi. L'agent répond toujours dans ta langue.

Le mode reste actif toute la session. Pour l'arrêter, dis `fluff back`, `normal mode` ou `mode normal`.

| Niveau | Ce qu'il fait |
|---|---|
| `lite` | Supprime les formules d'intro, de fin, les compliments et les offres creuses. Garde les explications. |
| `full` | **Par défaut.** Supprime tout le remplissage, donne la réponse en premier, garde une ligne de *pourquoi*. |
| `ultra` | TL;DR. Une phrase de réponse d'abord, puis 3 lignes max pour la suite. Le *pourquoi* seulement si tu le demandes. |

Change de niveau avec `fluff-be-gone lite`, `fluff-be-gone full` ou `fluff-be-gone ultra`.

> [!IMPORTANT]
> **Certains contenus ne sont jamais coupés, quel que soit le niveau :**
> - les avertissements de sécurité et les risques de perte de données
> - les confirmations avant une action irréversible
> - le code, les commandes, les chemins, les messages d'erreur et les versions, tels quels
> - ce qui n'a pas été fait ou pas vérifié
> - les étapes numérotées, dans l'ordre
> - les questions de clarification
> - une explication complète quand tu es perdu ou que tu demandes *pourquoi*

## Crédits

Inspiré de no-fluff, du repo agent-powerups, qui choisit le style télégraphique.

## Soutenir

Si ce projet t'a aidé, tu peux m'offrir un café ☕️ : le lien est en bas de la [page principale](./).

## Licence

[MIT](LICENSE)
