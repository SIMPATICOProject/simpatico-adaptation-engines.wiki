Workflow Adaptation Engine (WAE) is a component for adapting and simplifying the complex electronic modules according to the user profile. Specifically, the WAE server is used to store and maintain the adaptation models for different electronic modules.

# Workflow Data Model
The workflow model defines for the corresponding electronic module the instructions and instruments to adapt a module to the profile and the information available. It contains the following key elements
* the module identity (**uri** field)
* the corresponding eService ID (**eserviceId** field) 
* the internationalized name and description of the module (**name** and **description** fields)
* the high level model of the underlying module (**workflow** field) that describes the steps the module engages.
* the adaptation details and grounding (**blocks**, **fields**, etc) necessary for the adaptation execution.

The eService ID, the name, description, and high-level workflow model can be used by Servicepedia component in order to provide the explanations to the citizens. More specifically, the descriptive part of the workflow model contains
* ``name``: a map with the Module name in different languages (e.g., ``{ "it": "Iscrizione al nido" })``
* ``description``: a map with the Module description in different languages (e.g., ``{ "it": "Lorem ipsum ..." })`` 
* ``workflow``: a sequence of workflow logical steps that the user will follow when filling it in. Each step is an object with ``id``, ``name`` (map with different languages), and ``description`` (map with different languages). For example 

        "workflow": [
        {
          "id": "step1",
          "name": {
            "it": "Dati personali"
          },
          "description": {
            "it": "Compilare i dati personali del responsabile e il ruolo rispetto il bambino soggetto di iscrizione"
          }
        },
        {
          "id": "step2",
          "name": {
            "it": "Dati bambino"
          },
          "description": {
            "it": "Compilare i dati relativi al bambino soggetto di iscrizione"
          }
        },
        {
          "id": "step3",
          "name": {
            "it": "Dati famiglia"
          },
          "description": {
            "it": "Compilare i dati della famiglia (stato famiglia e i componenti del nucleo famigliare)"
          }
        },
        {
          "id": "step3",
          "name": {
            "it": "Dati dello stato economico"
          },
          "description": {
            "it": "Compilare i dati relativi allo stato economico della fmaiglia"
          }
        },
        {
          "id": "step4",
          "name": {
            "it": "Dati aggiuntivi"
          },
          "description": {
            "it": "Compilare i dati specifici che riguardano il bambino, la famiglia, oppure stato economico"
          }
        }
      ]

# WAE API

It is possible to perform search the existing API models using the following methods:
- Search models by module identity  (uri parameter)
- Search models by the corresponding e-service ID

The API can also be used to create, update, and delete the models.
