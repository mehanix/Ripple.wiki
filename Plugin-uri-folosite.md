Fiind o aplicatie Cordova (care este doar o platforma pentru crearea aplicatiilor mobile folosind tehnologii web), accesul la orice functionalitate nativa a telefonului (precum: camera foto, senzori, dar si storage-ul telefonului) se face prin intermediul unor plugin-uri.
Ionic, fiind un framework de dezvoltare al aplicatiilor mobile, ofera, de asemenea, o suita de pluginuri compatibile prin intermediul pachetului ionic-native.


Ripple se foloseste de urmatoarele plugin-uri:

### [cordova-plugin-local-notifications](https://github.com/katzer/cordova-plugin-local-notifications)
Acest plugin este folosit la trimiterea notificarii zilnice catre utilizator.

### [ionic-storage](https://ionicframework.com/docs/building/storage)
Plugin care permite salvarea datelor in memoria persistenta a telefonului. El este folosit pentru:
* Tinerea evidentei a subiectelor selectate, si a progresului utilizatorului in aplicatie (la a cata lectie a ajuns in fiecare subiect selectat)
* Tinerea evidentei a lectiilor adaugate la favorite

### [cordova-sqlite-storage](https://github.com/xpbrew/cordova-sqlite-storage)
Plugin folosit pentru operatii de tip CRUD pe baza de date a aplicatiei, care contine toate lectiile. Mai multe informatii [aici](https://github.com/mehanix/Ripple/wiki/Despre-baza-de-date).

### [cordova-sqlite-porter](https://github.com/dpa99c/cordova-sqlite-porter)
Plugin cu care populez baza de date la inceputul setarii aplicatiei.

