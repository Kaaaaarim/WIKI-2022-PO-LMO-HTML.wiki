## 1. Introduction

Sur cette page se trouve les explications pour ajouter un composant au site. En l'occurrence, le bloc `quote`. Les
fonctions auront une petite explication, mais pour plus d'informations, il faut se référer à la documentation du projet.

***

## 2. Prérequis
* [Installer NodeJS](https://github.com/divtec-cejef/2022-PO-LMO-HTML/wiki/Lancement-du-projet#installation-de-nodejs)
* [Récupérer le projet](https://github.com/divtec-cejef/2022-PO-LMO-HTML/wiki/Lancement-du-projet#r%C3%A9cup%C3%A9rer-le-projet-depuis-github)
* [Le projet GitHub](https://github.com/divtec-cejef/2022-PO-LMO-HTML)

***


## 3. Ajout du bloc dans le projet

### 3.1 Ajout dans la sidebar
* Dans l'explorer, allez dans le fichier `SideBar.vue` qui se situe dans le dossier `src` > `view`.
* Trouvez la div `element` qui se trouve en haut, dans la balise `template`. Elle contient les icônes qui permettent
  à l'utilisateur de placer des éléments sur son site. A la suite des autres blocs déjà présents, ajoutez le code
  du block-quote.

```html
        <!--Citation-->
<div id="block-quote" class="div-block" @click="this.newElement('block-quote')">
  <img id="img-quote" alt="Logo Citation" class="img-icons" draggable="false"
       src="@/assets/icons-bloc/quote.png"
       title='Ajouter une citation'>
</div>
```
* Une fois le code ajouté, il est nécessaire pour l'affichage d'avoir des images. Dans le dossier
  `src` > `assets` > `icons-bloc`, ajoutez les icônes du bloc. Lien vers les images [<a href="https://postimg.cc/gallery/5MLzYVn" target="_blank">ici</a>]

Ensuite, pour l'effet au hover ajouter dans les balise <style>(le css) 
```css 
#img-quote:hover {
    content:url("@/assets/icons-bloc/quote-hover.png";
)} 
```

***



### 3.2 Gestion du nouvel élément

* Ensuite, allez dans le fichier `HomeMain.vue` qui se trouve dans le dossier `components` puis, situez la fonction
  `newElement()`.

  > `newElement()` permet d'ajouter un nouvel élément sur la page. Elle ajoute aussi ce dernier dans la liste des
  > éléments du site. Cette fonction est appelée lorsque l'utilisateur clique sur un bloc.

* Ajouter au switch qui se trouve dans la fonction, à la suite des `case`, celle du block-quote.
  Elle contiendra :
```javascript
case "block-quote":
 website.innerHTML += "<q id=" + this.index + " class='quote element'>Pas besoin de réinventé la roue</q>\n";
 this.$store.state.placedElementList.push("<q>Quote</q>");
 break;
```

***


### 3.3 Définition du style du bloc

* Ouvrez le fichier `StyleView.vue` qui se trouve dans le dossier `views`. En haut dans la balise `template`,
  ajoutez une condition au `v-else-if="SelectedElementType==='titre'` pour que le `block-quote` soit pris en compte
  comme le titre. Cela vous permettra de modifier son CSS.

```javascript
v-else-if="SelectedElementType==='titre' || SelectedElementType==='quote'"
```

***


### 3.4 Gestion de l'HTML

* Pour ajouter la gestion de l'HTML du bloc, allez dans le fichier `HomeMain.vue` qui se trouve dans le
  dossier `components` > `views` et rendez-vous dans la fonction `displayHTMLCode()`.

  > `displayHTMLCode()` permet d'afficher le code HTML du site. Elle est appelée lorsque qu'il y a une mise à jour des
  éléments du site.

* A la fin du switch, ajoutez une condition pour que le `block-quote` soit
  pris en compte grâce à ce code :
```javascript
else if (code.replaceAll('\n', '').replaceAll(' ', '').startsWith('<q')) {
  code = code.replaceAll('&lt;', '"');
  code = code.replaceAll('&gt;', '"');
  code = code.replace(/<q.*?>/, '<q>');
  formatedCode += code.slice(0, code.indexOf('</q>') + 4) + '\n';
  code = code.replace(/<q.*?\/q>/, '');
}
```

***


### 3.5 Gestion du CSS

* Encore dans `HomeMain.vue`, faire de même pour la fonction `displayCSSCode()`.

  > `displayCSSCode()` permet d'afficher le code CSS du site. Elle est appelée toutes les secondes pour éviter une
  surcharge dûe à la récupération du CSS.
```javascript
case elementClass.includes("quote") :
 formatedElementName = colorElement + "quote_" + elementId + " </span> ";
 listElementStyles.push(colorProprerty + "font-size : </span>" + elementCSS.getPropertyValue("font-size") + ";");
 listElementStyles.push(colorProprerty + "font-family : </span>" + elementCSS.getPropertyValue("font-family") + ";");
 listElementStyles.push(colorProprerty + "text-align : </span>" + elementCSS.getPropertyValue("text-align") + ";");
 listElementStyles.push(colorProprerty + "text-decoration : </span>" + elementCSS.getPropertyValue("text-decoration") + ";");
 listElementStyles.push(colorProprerty + "font-weight : </span>" + elementCSS.getPropertyValue("font-weight") + ";");
 listElementStyles.push(colorProprerty + "font-style : </span>" + elementCSS.getPropertyValue("font-style") + ";");
 listElementStyles.push(colorProprerty + "color : </span>" + elementCSS.getPropertyValue("color") + ";");
 break;
```

***


* Plus haut dans la fonction se trouve un switch qui vérifie l'élément sélectionné. Ajoutez le `block-quote` dans ce switch.
```javascript
|| elementClass.includes("quote")
```
### 3.6 Ajout de style

Le `block-quote` est ajouté, il est nécessaire de lui donner du style. Il changera son opacité et ajoutera une bordure pour le distinguer.

* Dans `HomeMain.vue`, rendez-vous dans la partie CSS et ajouter le code suivant :
```CSS
q {
  display: block;
  border-left:3px #2b2828 solid; color: #423f3f;
  padding-left: 10px;
  opacity: 80%;
}
```

***


### 3.7 Lancement du projet

Voici, vous avez ajouté le bloc `block-quote` au site. Il ne vous reste plus qu'à le lancer en local pour voir le
résultat. Une documentation sur comment lancer le site en local est
disponible [<a href="https://github.com/divtec-cejef/2022-PO-LMO-HTML/wiki/D%C3%A9marrage%20de%20l'activit%C3%A9#local">ici</a>]

***


### 3.8 Résultat souhaité

Une fois le site lancé et la connexion effectuée, le site devrai ressembler à cela : 

<img width="960" height="540" src="https://user-images.githubusercontent.com/70138284/193831780-45f39b03-e1dd-4a0e-be35-d9ec5e086e51.png">