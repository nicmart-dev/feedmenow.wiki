
## UI

Used Gemini to help create boilerplate React.js code for User Preferences page using initial prompt https://g.co/gemini/share/0c05f73c4a9f

### Multi select control
We are using https://www.npmjs.com/package/react-select package for multi select control with great UX, which was used in a previous project https://github.com/nicmart-dev/bundletv

#### Custom user input

To support custom user input (after all this page holds parameters then passed to Gemini to recommend a recipe), we are using https://react-select.com/creatable

We are Using https://www.npmjs.com/package/react-select package for multi select control with great UX, which was used in a previous project https://github.com/nicmart-dev/bundletv

### List of cuisines from API


* Getting list from https://www.themealdb.com/api.php using endpoint `https://www.themealdb.com/api/json/v1/1/list.php?a=list` by using an Express server route.

  <img alt="image" src="https://github.com/user-attachments/assets/705eb14a-0eb9-4f93-b3d0-21a9ea3e3bc3">

### (Future) Get more fields by API 
Potentially could be extended to get list of diet types, etc. by using API https://spoonacular.com/food-api/console that uses free API key with max 150 calls/ day.