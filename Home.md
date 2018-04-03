# #WildlifeHealthTracker
Monitoring human and animal tropical diseases with mobile apps for data-collection.

**A collaborative project of [Unite Ideas](https://ideas.unite.un.org) for the Fundação Oswaldo Cruz (Fiocruz) of the Ministry of Health, Brazil.** 

This documentation is dedicated to the mobile apps created for the Unite Ideas challenge for the SISS-Geo system. Read on to learn more about the requirements and uses of these apps.


# Project Background

Environmental changes may cause serious impacts on biodiversity, with major repercussions on health. Due to the degradation of environments, vectors and hosts approach human populations in search of food and shelter or to escape from their predators, thus increasing the risk of transmission of zoonotic infections. Monitoring the circulating pathogens in nature or on the borders between rural and urban environments before they reach humans is a challenge, especially for countries with continental dimensions like Brazil.

The Information Center on Wildlife Health (CISS) of the Oswaldo Cruz Foundation (FIOCRUZ) in Brazil is a virtual place for continuous, dedicated development of the theme of wildlife and human health, aimed at consolidating knowledge, action, and policies that can jointly strengthen the conservation of Brazilian biodiversity and improve human health as well as all forms of good practices for sustainable development.

SISS-Geo is a platform developed collaboratively by CISS and the Brazilian National Laboratory for Scientific Computing (LNCC) for recording field observations of animals through mobile communication, which are then processed and analyzed.
From common individuals to specialists, anyone can participate in this monitoring effort – tourists, farmers, ecotourism guides, birdwatchers, contractors, and technicians and specialists in health, environment, and livestock. 
Based on recorded observations of animals with their possible abnormalities (such as wounds or unusual behavior) and characteristics of the environment in which the observations were made, SISS-Geo generates alerts on incidents in the wild fauna. These alerts are investigated by the proper sectors, with the support of the Wildlife Health Laboratory Network and specialists, to confirm or rule out the pathogens potentially associated with the alert. This informa tion is made available to decision-makers and society, and provides the basis for developing prediction models. The ultimate goal is to allow for acting before the diseases affect humans and other animals.

# High level vision

To broaden the use of the SISS-Geo system and spread the importance of the relationship biodiversity and health, new solutions to improve the involvement of the collaborators are necessary, specially:

* Recognizing: records with high image quality;  records of endangered species; records of epizootics (dead or abnormal animals), records in remote areas where fauna data are scarce, and the hierarchical combination of these criteria, and others records that have helped in disease prevention actions. 

* Just as important is a new space of communication between collaborators.

 More about the SISS-Geo system can be seen [here](http://morcego.siss.lncc.br:8080/index.xhtml)  

# Desired Features

* Automatic image classification
* Communication between community members

# Additional features

* Offline data collection


# Key modules or components expected
* Mobile version (Android and iOS)

# Other requirements
* Languages included for the interface. Portuguese and English
* Accessibility
* Documentation


# Data Access
**Structure required to access SISS-Geo data:**

```Pearl
ParametroJson : {
//object header
cabecalho : { Cabecalho },
login : { Login },
//id register
idRegistro : { Long },
//id from photo
idFoto : { Long }
}

Cabecalho : {
//App version
versaoAplicativo : { String },
//Details of cellphone (Android or iOS)
detalhesCelular : { String },
//code from user session
codigoSessao : { String },
//id from user
idColaborador : { Long}
}

Login : {
//user, login
String usuario;
//password
String senha;
//code if forgot password or oldest password if want to change
String codigo;
}

RegistroGlobal : {
//Id register
idRegistro : { Long },
//location in sirgas 2000
latitude : { Double },
longitude : { Double },
//some information from name of animal
//the register can be more than one animal, so this field
bring all in a String
informacaoAnimal : { String },
//data format dd/MM/yyyy
data : { String },//number foto in a register
qtdFoto : { Integer }
}

Foto : {
//id from Photo
id : { Long };
//photo
foto : { byte[] };
}
```

**Services - All services received ParametroJson how parameter and all services are POST**

* http://sissgeo-dev.fiocruz.br:8080/json/buscarRegistrosMapa

It's required: parametroJson -> cabecalho

```
if is correct
  return List<RegistroGlobal>
eles
  return status code 444 and message error(in Portuguese) [Server error]
```

* http://sissgeo-dev.fiocruz.br:8080/json/buscarThumbnailsRegistro

It's required: parametroJson -> idRegistro and cabecalho

```
if is correct
  return List<Foto> //all photo will be thumbnails
else
  return status code 444 and message error(in Portuguese) [Server error]
```

* http://sissgeo-dev.fiocruz.br:8080/json/buscarFoto

It's required: parametroJson -> idFoto and cabecalho

```
if is correct
  return Foto //original photo
else
  return status code 444 and message error(in Portuguese) [Server error]
```
