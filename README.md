<p align="center"><img src="images/banniere.png" alt="Contralyss : Les contrats et le personnel, sans rien oublier. Pour Mac et Windows." width="100%"></p>

<p align="center">
  <a href="https://github.com/thh4ns/contralyss-releases/releases/latest"><img src="images/mac.png" alt="Télécharger Contralyss pour Mac" width="320"></a>
  &nbsp;
  <a href="https://github.com/thh4ns/contralyss-releases/releases/latest"><img src="images/windows.png" alt="Télécharger Contralyss pour Windows" width="320"></a>
</p>

<p align="center">Les boutons ouvrent la dernière version. Prenez ensuite le fichier de votre ordinateur, dans « Assets ».</p>

## Installer avec une commande

```
npx saint-claire contralyss
```

À coller dans le **Terminal** sur Mac, ou dans l’**Invite de commandes** sur Windows. Il faut d’abord installer [Node.js](https://nodejs.org), version LTS. Si une confirmation est demandée, tapez `y`.

## Quel fichier choisir ?

| Votre ordinateur | Fichier à télécharger |
|---|---|
| **Mac**, Apple ou Intel | celui qui finit par **`_universal.dmg`** |
| **Windows** 64 bits | celui qui finit par **`_x64-setup.exe`** |

Les autres fichiers (`.sig`, `.tar.gz`, `latest.json`) servent aux mises à jour automatiques. Le `.msi` est réservé aux installations faites par un service informatique.

## Installer Contralyss

<details open>
<summary><b>Sur Mac</b></summary>

1. Ouvrez le fichier `.dmg`, puis glissez **Contralyss** dans **Applications**.
2. Ouvrez Contralyss. L’application n’est pas enregistrée auprès d’Apple : le Mac peut donc la bloquer la première fois.
3. Dans ce cas, allez dans **Réglages Système → Confidentialité et sécurité**, puis cliquez sur **Ouvrir quand même**.
4. Si ce bouton n’apparaît pas, ou si le Mac dit que l’application est endommagée, contactez l’administrateur de l’établissement.

</details>

<details open>
<summary><b>Sur Windows</b></summary>

1. Ouvrez le fichier `-setup.exe` et suivez les étapes.
2. Si Windows affiche « Windows a protégé votre ordinateur », cliquez sur **Informations complémentaires**, puis sur **Exécuter quand même**.

</details>

> [!IMPORTANT]
> Téléchargez Contralyss **uniquement depuis cette page**. Si vous avez un doute sur un fichier reçu autrement, ne l’ouvrez pas.

Connectez-vous ensuite avec votre **compte Contralyss habituel**.

## Dans l’application

<table>
  <tr>
    <td width="50%"><img src="images/tableau-de-bord.png" alt="Tableau de bord de Contralyss avec les contrats, inscriptions et renouvellements"></td>
    <td width="50%"><img src="images/contrats.png" alt="Page des contrats avec les échéances des prochains jours"></td>
  </tr>
  <tr>
    <td><b>Ce qui vous attend aujourd’hui</b><br>Inscriptions, contrats à signer, renouvellements et postes.</td>
    <td><b>Contrats et échéances</b><br>Les contrats qui se terminent bientôt sont affichés en premier.</td>
  </tr>
</table>

<sub>Captures faites avec des données fictives.</sub>

- **Contrats, renouvellements et évolutions de poste**
- **Inscriptions** pour la rentrée suivante
- **Dossiers du personnel**, absences, incidents et mouvements de grève
- **Alertes** sur les échéances à ne pas manquer

## Mises à jour

Quand une nouvelle version sort, Contralyss vous le propose à l’ouverture. Acceptez : l’application s’installe et redémarre toute seule. Rien ne s’installe sans votre accord, et chaque mise à jour est vérifiée avant d’être installée.

[Voir toutes les versions](https://github.com/thh4ns/contralyss-releases/releases)

---

<p align="center"><sub>Contralyss · Ensemble Scolaire Saint-Claire<br>Ce dépôt contient seulement les installateurs, le code source est privé. Un problème ? Contactez l’administrateur de l’établissement.</sub></p>
