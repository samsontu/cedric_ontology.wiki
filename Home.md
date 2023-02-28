# The CEDRIC Ontology 
The CEDRIC is designed to support the specification of a research team's requests for data from the CEDRIC data repository.  It defines a **DataRequest** as consisting of a **Requester**, **ResearchTeam**, and a **DataSetSpec**. 

A **DataSetSpec** consists of one or more **EHRDataCollection**, where each **EHRDataCollection** is designed to specify a query involving one or more one or more **EHRClass**s. The **EHRDataCollection** may have more or more **DataElementSelection** or **DataElementCollectionSelection**. 

A **DataElementSelection** points to a **DataElement** defined by an *attribute* (e.g., birthday)of an EHR class and can specify a **FilterRule** and a **DataManipulationTechnique** that should be applied to the data element. A **DataElementCollectionSelection** is similar to a **DataElementSelection**, except that it points to a **DataElementCollection** of **DataElement**s (e.g., longitude and latitude).

A **DataElement** has a *privacy level* and possible **RowDataManipulationTechnique**s or **PopulationDataManipulationTechnique**s. 

![CEDRIC](https://user-images.githubusercontent.com/1760964/221706732-d5780d03-30fa-4ca1-b12b-129e5c64240a.jpg)

A **Requestor** is a **Person** playing a **RequestorRole**. A **Person** is affiliated with one or more **Organization**, of which **ResearchTeam** is a kind.