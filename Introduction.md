This repository is a **template** intended to be used to create new repositories related to the [MES-CoBraD](https://www.mes-cobrad.eu/) platform.

## Getting Started

This repo has the following structure:

```
+--- .github/
+--- .editorconfig
+--- .gitattributes
+--- .gitignore
+--- CONTRIBUTING.md
+--- docker/
|     +--- docker-compose.yml
|     +--- Dockerfile
+--- README.md
+--- src/
```

### README file
The **README** is a template for writing the README of the application. It contains several sections that the developer should fill-in and populate according to the project specificities.

### CONTRIBUTING file
The **CONTRIBUTING** is a file describing the contribution guideline that all the contributors to the project must be compliant to.

### .gitignore file
The **.gitignore** is a default gitignore that covers the a good part of the standard IDE and languages. Of course, once the new project is created, it can be changed according to the project specific needs.

### .editorconfig file
The **.editorconfig** is the file that contains all the code base style guidelines (indentation depth, parentesis positioning, etc..) the code bases must adhere to. It is, for now, more focused on JAVA language. 
For further information about usage and customisation, please refer to the [official editor config documentation](https://editorconfig.org/)

### src folder
The **src** folder is intended for the actual source-code of the application the developer will write.

### docker folder
The **docker** folder contains an empty *Dockerfile* and an empty *docker-compose.yml* file. They must be fulfilled according to project specific characteristics.
The Dockerfile will be used for automatically building the distributable docker image. The docker-compose is, instead, intended only for local development purposes.

### .github folder
The **.github** folder is the one that will contains all the github related material, like:
- CI pipeline description
- Pull Request templates
- Issue templates
- etc..