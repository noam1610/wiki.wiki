## Dealing with icons and splash 

The following tutorial will target the mcfly generator.  
For more information you can check the ionic documentation:
http://ionicframework.com/docs/cli/icon-splashscreen.html  

### Icons 

First you need to add a platform.
Let's deal with android.

Adding plateform:

```bash
cordova platform add android
```

Then go to dist/app/dev and add a **resources** folder.
Create an android folder and in the android folder a icon folder.  
Then add your **icon.png** in resources/android/  

Once it's done, from the dist/app/dev folder run the following command:  
```bash
ionic resources --icon 
```

### Splash 

First you need to add a platform.
Let's deal with android.

Adding plateform:

```bash
cordova platform add android
```
  
Then go to dist/app/dev and add a **resources** folder.
Create an android folder and in the android folder a splash folder.  
Then add your **splash.png** in resources/android/  

Once it's done, from the dist/app/dev folder run the following command:  
```bash
ionic resources --splash 
```




