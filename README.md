# TP12 – Service SOAP avec Apache CXF


![WSDL du service HelloService](Screenshot_20261207_102419.png)


![Requête SayHello et réponse SOAP](Screenshot_20261207_102729.png)



![Requête FindPerson et réponse SOAP](Screenshot_20261207_102857.png)


![Résultat de ClientDemo dans IntelliJ](Screenshot_20261207_102936.png)



Nous arrêtons `Server`, lançons `SecureServer`, puis importons le [WSDL du service sécurisé](http://localhost:8080/services/hello-secure?wsdl) dans SoapUI.


![SOAP Fault sur le service sécurisé sans jeton](Screenshot_20261207_105115.png)



![Réponse du service sécurisé avec un en-tête WS-Security](Screenshot_20261207_110117.png)

Dans SoapUI, nous avons créé une configuration WS-Security sortante avec une entrée `Username` et le type `PasswordText`. Pour appliquer le jeton à la requête, nous avons utilisé **clic droit dans l’éditeur XML → Outgoing WSS → Student**. L’en-tête SOAP contient alors `wsse:Security`. Le service accepte la requête `FindPerson` pour `P-777` et renvoie `Ada Lovelace`, âgée de `36` ans.
