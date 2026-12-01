# REPONSES.md — TP JDBC / Maven — IsepCash

## Partie 1
1. **groupId** : organisation/domaine qui produit le projet (ex. `sn.isep.dbe`) ; **artifactId** : nom du projet (`isepcash-jdbc`) ; **version** : version du livrable (`1.0-SNAPSHOT` = en développement). Les trois ensemble identifient de façon unique un artefact Maven.
2. `C:\Users\<votre-nom>\.m2\repository\com\mysql\mysql-connector-j\9.1.0\mysql-connector-j-9.1.0.jar`
3. `com.google.protobuf:protobuf-java` apparaît : c'est une **dépendance transitive**. Connector/J en a besoin, donc Maven la télécharge automatiquement avec lui.
4. `target/` contient les fichiers générés (`classes/` avec les `.class` compilés). On ne le pousse pas sur GitHub car il est régénéré par `mvn compile` et propre à ma machine. Le `.gitignore` contient `target/`.