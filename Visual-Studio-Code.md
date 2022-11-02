**Extensions :**  
  
| Extension | Description | Lien |  
| ------ | ------ | ------ |  
| Laravel Blade Snippets | Snippets pour Laravel | [lien](https://marketplace.visualstudio.com/items?itemName=onecentlin.laravel-blade) |  
| PHP IntelliSense | Intellisense pour PHP | [lien](https://marketplace.visualstudio.com/items?itemName=zobo.php-intellisense) |  
| GitLens | Git blame/history/etc. | [lien](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens) |  
| Material Icon Theme | Affiche des icônes pour les dossiers et fichiers | [lien](https://marketplace.visualstudio.com/items?itemName=PKief.material-icon-theme) |  
  
Configuration `settings.json` :  
  
```
{
    "[php]":{
        "editor.formatOnSave": true
    },
    "[blade]": {
        "editor.formatOnSave": true
    },
    "blade.format.enable": true,
    "files.associations": { 
        ".blade.php": "blade",
        ".tpl": "html"
    },
}
```  