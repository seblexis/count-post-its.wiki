Sources
* [Article on business layer, with diagram of .NET Framework application](https://www.thereformedprogrammer.net/architecture-of-business-layer-working-with-entity-framework/)

First attempt
![](https://github.com/seblexis/count-post-its/blob/master/research/layer_diagram1.jpg)

Explanation:
* Each layer is it's own project
* [Some](https://www.thereformedprogrammer.net/architecture-of-business-layer-working-with-entity-framework/) distinguish between service and business layer. Not quite sure what it is.
* [Others](https://martinfowler.com/eaaCatalog/serviceLayer.html) talk of the service layer "encapsulating the business logic"

Questions:
* Is the distinction between service and data layer necessary? As Accord.NET provides classes for image recognition, there is no "sending" of pictures to some API which spits back a response ("3 rectangles"). Rather, the classes do that. Invoking a class can be seen as part of the service layer.