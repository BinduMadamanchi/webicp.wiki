### WEB PROGRAMMING ICP-5
### NAME : NAGA BINDU MADAMANCHI
### STUDENT ID : 21
### INSTRUCTOR : VIJAYAKUMARI YERUVA

### Task-1:

* To create an application in Angular which displays nearby restaurants.

### Approach Followed:

For this, firstly I have downloaded the given source code and then modified the 'search-recipe-component.ts' type script file by adding the call to the FourSquare API, by passing the required parameters like ClientID, ClientSecret key and near parameters.
In order to get the ClientID and ClientSecret keys, i have created the developer account from [https://developer.foursquare.com/docs/api/venues/search](https://developer.foursquare.com/docs/api/venues/search). Then I have created an Application for getting these keys and I have used the same in the code.
I have initialized all the fields seperately and then appended all the parameters to the http call in order to make call to places API for displaying all the near places.

### Output:

![](https://github.com/BinduMadamanchi/webicp/blob/master/ICP6/Documentation/Output.JPG?raw=true)

![](https://github.com/BinduMadamanchi/webicp/blob/master/ICP6/Documentation/Output1.JPG?raw=true)


### Task-2:

* To create an application in Angular which displays recipes.

### Approach Followed:

For this, firstly I have used and modified the code from Task-1. Have added the code for call to the Recipe API in 'search-recipe-component.ts' module.
In order to get the recipe details, when the user search for a recipe, I have used the EDAMAM API.
As to get the Keys for EDAMAM API,I have created the developer account from [https://developer.edamam.com/admin/applications](https://developer.edamam.com/admin/applications) and then collected the keys and used the same in the task-2.
 I have initialized all the fields seperately and then appended all the parameters to the http call in order to make call to places API for displaying all recipes along with URL's.

### Output:

![](https://github.com/BinduMadamanchi/webicp/blob/master/ICP6/Documentation/Output.JPG?raw=true)

![](https://github.com/BinduMadamanchi/webicp/blob/master/ICP6/Documentation/Output1.JPG?raw=true)



