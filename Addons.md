# Bienvenue sur le wiki pour créer votre propre addon


# Création d'addon
Pour commencer, allez dans `config.bat`, dans toolsb, addons et créer un dossier avec votre nom d'auteur, par exemple `UTrosh`

![image](https://user-images.githubusercontent.com/73399986/202239803-7511a020-b548-4f86-9ad2-0478fac9e414.png)

Ensuite créer un nouveau fichier en javascript avec le nom de votre addon, par exemple `request.js`

![image](https://user-images.githubusercontent.com/73399986/202240170-34767f45-2e31-4058-b616-578ffa2ff177.png)

Pour ma part, j'utilise visual studio code pour développer, enfin bref modifier votre addon avec votre logiciel préféré.

![image](https://user-images.githubusercontent.com/73399986/202240519-207d6a5c-c095-4720-9d2d-1d550de6fa86.png)

Nous allons inséré le code d'exemple : 
```
module.exports = {
    name: "nomdelacommande",
    run: async() => {
        console.log('Mon superbe addons')
    }
}
```js,

![image](https://user-images.githubusercontent.com/73399986/202240962-671fa6e3-71bb-41f1-9a11-7637130106c0.png)

Et voila, plus qu'a modifié ce que vous voulez, `name: "nomdelacommande"` correspond au nom quand on executera la commande dans le terminal

