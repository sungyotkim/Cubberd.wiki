## Technologies & Technical Challenges

Cubberd is a MERN fullstack web app built to fetch recipes based on the ingredients the user wishes to include/exclude in the recipe. A key technology in this webapp will be the Edamam api which will be used to fetch the recipe data

##### Key techonologies:
  - API: [Edamam](https://developer.edamam.com/)
  - Backend: MongoDB/Express
  - Frontend: React/Node.js 


### Backend: MongoDB/Express 
The Cubberd backend will be built on MongoDB where user auth and other data will be stored in a non relational database. The app will require a user and food-item models whose schemas will be built out as Mongoose models and whose data will be in the form of document-structures. Cubberd will use Express to route HTTP requests and configure Middleware in order to turn the backend into an API from which our frontend will fetch information. 

Technical challenges:
* Limiting the number of requests made to recipe API
* Developing an exhaustive list of food-items from which users can create a Cubberd

### Frontend: React/Node.js 

The website will be presented in a visually interactive manner in which the user is given a kitchen-like environment that will allow them to interact with the ingredients to search and filter for specific recipes involving their selections. Users will be able to search for an ingredient that exists in their cupboard/pantry to find recipes that can be feasibly made using what they have. Should a recipe include more than what the user may have, the app will also provide a grocery list for the missing ingredients. Additionally, a corkboard will be available for the user to store collections of recipes they wish to favorite or plan to cook later in the week.

Technical challenges: 
  - Rendering interactive animations and css styling to replicate visually pleasing kitchen-like environment
  - Fetching appropriate ingredients/recipes based on user input
  - Implementing filters to omit certain recipes if provided
  - Developing a unique and personalized styling for the web app
  - Creating icons for each ingredient