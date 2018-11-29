### First attempt
![](https://github.com/seblexis/count-post-its/blob/master/research/layer_diagram1.jpg)

Source: [Article on business layer, with diagram of .NET Framework application](https://www.thereformedprogrammer.net/architecture-of-business-layer-working-with-entity-framework/)

Explanation:
* Each layer is it's own project
* [Some](https://www.thereformedprogrammer.net/architecture-of-business-layer-working-with-entity-framework/) distinguish between service and business layer. Not quite sure what it is.
* [Others](https://martinfowler.com/eaaCatalog/serviceLayer.html) talk of the service layer "encapsulating the business logic"

Questions:
* Is the distinction between service and data layer necessary? As Accord.NET provides classes for image recognition, there is no "sending" of pictures to some API which spits back a response ("3 rectangles"). Rather, the classes do that. Invoking a class can be seen as part of the service layer.

### Second attempt 
![](https://github.com/seblexis/count-post-its/blob/master/research/layer_diagram2.jpg)

[Source](https://www.codeproject.com/articles/36847/%2fArticles%2f36847%2fThree-Layer-Architecture-in-C-NET-2) 

Explanation:
* Distinction into presentation, business and data tier
* Business tier takes care of the business logic. It is seperated into: Business logic layer, data layer, and value object
  * Data layer: builds queries based on business logic layer and passes them to database.
  * value object: class with GET and SET method. Used to pass data from class to class. Directly connected to business
logic layer and presentation layer
  * business logic layer: receives user input, passes it onto data layer and receives it back. Transforms output from data layer into value object. 
* _Judgement_: we don't need data tier.
* _Judgement_: Our value object will be the result of the image recognition. Storing information on:
  * Is there a rectangle/square in the image?
  * If so, how many?
  * What are their colours? 
* _Speculation_: we might not need data layer as it is about access to data tier. We don't have a data tier
