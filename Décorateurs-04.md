Nous allons écrire une fonction qui simule faire quelque chose de « long ». Écrivez une fonction `long_call(value:int)` qui retourne le carré de la valeur en paramètre. Ajoutez dans cette fonction l’instruction `time.sleep(1)`. Vous pouvez observer que le temps d’exécution prends 1 secondes.

Créez un décorateur qui permet de mettre la valeur calculée en cache. Si la fonction est rappelée avec une valeur déjà calculée, elle ne refait pas le calcul mais retourne la valeur en cache.
