We want to recommend possible recipes parsing inputs like list of ingredients and other preferences to an AI engine

A suggested route to recommend recipes using AI is to add an AI node in an [n8n workflow](https://github.com/nicmart-dev/feedmenow/wiki/n8n-workflow) 

Existing solutions in the recipe space to explore: https://www.mskog.com/posts/recipe-extraction-with-n8n-and-chatgpt
or other existing n8n ready-to-use AI templates: https://n8n.io/workflows/?categories=AI

# Google Gemini API (OpenAI API Free Alternative)
## [Google Gemini API](https://aistudio.google.com/)
- Up to 1 million free tokens
- Approx 1,000 tokens used per API request (equivalent to 1,000 API requests)

## Sample API Request Setup
- Using hard-coded prompt
- Prompt should be updated with dynamic user input data
```
const { PORT } = process.env || 8080;
const { GoogleGenerativeAI } = require("@google/generative-ai");

// Access your API key as an environment variable (see "Set up your API key" above)
const genAI = new GoogleGenerativeAI(process.env.API_KEY);

// Get all projects
const getAllRecipes = async (_req, res) => {
const model = genAI.getGenerativeModel({ model: "gemini-1.5-flash" });

const prompt = "Take the input of ingredients (5 eggs, 2 packs cherry tomatoes, 1 loaf whole wheat bread, sesame seeds, dried alpaca meat, garlic, salt, olive oil, potatoes, tortilla chips 500g, 1kg white rice, kimchi, instant ramen, rosemary) and clean/organize them into a table. If there is no weight or amount listed, then do not include it in the table. Make it short and don't add explanations. If the input is not in English then translate it to English. Do not keep the other language. Using the ingredients in the table, come up with recipes that could be created using these ingredients. Don't include recipes that require any missing ingredients. Each recipe should contain a name, serving amount, kcal, protein, carbs, fat, cooking time, cuisine type (i.e. French, Japanese, Mexican, etc), and number of ingredients from the table that will be required to cook the recipe. Add a step-by-step cooking guide for the recipe. Avoid generic recipes like simple white rice or toast with jam that only require one or two ingredients. Return each recipe as its own JSON object following the format {'Recipe Name': name of recipe, 'ingredients': necessary ingredients with specific amount, 'cooking_guide': specific step-by-step guide for how to make the recipe, 'nutrient_info': calories, protein, carbs, fat of the recipe, 'cooking time': cooking time in minutes, 'cuisine': type of cuisine (i.e. French, Italian, Korean, Russian, etc), 'serving_amount': how many people the recipe can serve}.";

const result = await model.generateContent(prompt);
const response = await result.response;
const text = response.text();
res.status(200).send(text);
};

module.exports = { getAllRecipes };
```

## Sample Response
- To use Regex to clean up response data
```json
{
"Recipe Name": "Kimchi Fried Rice",
"ingredients": {
"white rice": "1kg",
"kimchi": "as needed",
"eggs": "2",
"sesame seeds": "as needed",
"garlic": "2 cloves",
"olive oil": "2 tbsp"
},
"cooking_guide": [
"Cook the white rice according to package instructions.",
"Heat olive oil in a large skillet or wok over medium heat.",
"Add chopped garlic and sauté for 30 seconds until fragrant.",
"Add chopped kimchi and sauté for 2-3 minutes.",
"Add cooked rice and stir-fry for 5-7 minutes until heated through.",
"Crack in two eggs and scramble them into the rice mixture.",
"Season with salt and pepper to taste.",
"Garnish with sesame seeds and serve hot."
],
"nutrient_info": {
"kcal": "400-500",
"protein": "20-25g",
"carbs": "80-90g",
"fat": "10-15g"
},
"cooking time": "20",
"cuisine": "Korean",
"serving_amount": "4"
}
```

```json
{
"Recipe Name": "Spicy Kimchi Ramen",
"ingredients": {
"instant ramen": "1 pack",
"kimchi": "as needed",
"dried alpaca meat": "50g",
"garlic": "1 clove",
"sesame oil": "1 tbsp"
},
"cooking_guide": [
"Cook ramen noodles according to package instructions.",
"While noodles are cooking, heat sesame oil in a small pan over medium heat.",
"Add minced garlic and sauté for 30 seconds until fragrant.",
"Add dried alpaca meat and cook until browned.",
"Add kimchi and cook for 1-2 minutes.",
"Pour ramen broth into the pan and bring to a simmer.",
"Add cooked ramen noodles and stir to combine.",
"Serve hot and garnish with additional kimchi if desired."
],
"nutrient_info": {
"kcal": "500-600",
"protein": "25-30g",
"carbs": "80-90g",
"fat": "15-20g"
},
"cooking time": "10",
"cuisine": "Korean",
"serving_amount": "1"
}
```

```json
{
"Recipe Name": "Garlic & Rosemary Potatoes",
"ingredients": {
"potatoes": "500g",
"garlic": "3 cloves",
"olive oil": "2 tbsp",
"rosemary": "1 sprig"
},
"cooking_guide": [
"Preheat oven to 400°F (200°C).",
"Wash and cut potatoes into bite-sized pieces.",
"In a large bowl, toss potatoes with olive oil, minced garlic, and chopped rosemary.",
"Season with salt and pepper to taste.",
"Spread potatoes in a single layer on a baking sheet.",
"Bake for 20-25 minutes, or until tender and golden brown."
],
"nutrient_info": {
"kcal": "250-300",
"protein": "5-10g",
"carbs": "40-50g",
"fat": "10-15g"
},
"cooking time": "25",
"cuisine": "Mediterranean",
"serving_amount": "2-3"
}
```

```json
{
"Recipe Name": "Tortilla Chips & Salsa",
"ingredients": {
"tortilla chips": "500g",
"cherry tomatoes": "2 packs",
"garlic": "1 clove",
"olive oil": "1 tbsp",
"salt": "as needed"
},
"cooking_guide": [
"Wash and chop cherry tomatoes.",
"In a small bowl, combine chopped tomatoes, minced garlic, olive oil, and salt.",
"Mix well and let sit for 10 minutes to allow flavors to meld.",
"Serve salsa with tortilla chips."
],
"nutrient_info": {
"kcal": "300-400",
"protein": "5-10g",
"carbs": "60-70g",
"fat": "10-15g"
},
"cooking time": "10",
"cuisine": "Mexican",
"serving_amount": "2-3"
}
```

```json
{
"Recipe Name": "Sesame Garlic Bread",
"ingredients": {
"whole wheat bread": "1 loaf",
"garlic": "2 cloves",
"olive oil": "2 tbsp",
"sesame seeds": "as needed"
},
"cooking_guide": [
"Preheat oven to 350°F (175°C).",
"Slice the loaf of bread into 1/2 inch thick slices.",
"In a small bowl, combine minced garlic and olive oil.",
"Brush garlic mixture onto both sides of each bread slice.",
"Sprinkle sesame seeds over the bread slices.",
"Place bread slices on a baking sheet and bake for 5-7 minutes, or until golden brown and crispy."
],
"nutrient_info": {
"kcal": "200-250",
"protein": "5-10g",
"carbs": "40-50g",
"fat": "5-10g"
},
"cooking time": "7",
"cuisine": "Mediterranean",
"serving_amount": "4"
}
```

# Used Prompt

## Partially Static

The prompt takes in the ingredients passed from the front-end and places them inside a large prompt to be passed to the n8n workflow:

Here is the version of the prompt used for <a href="https://buildspace.so/">Buildspace</a> Project deployment. Note where the recipe value will be inserted:

```Take the input of ingredients (${recipe}) and clean/organize them into a table. If there is no weight or amount listed, then do not include it in the table. Make it short and don't add explanations. If the input is not in English then translate it to English. Do not keep the other language. Using the ingredients in the table, come up with recipes that could be created using these ingredients. Don't include recipes that require any missing ingredients. Each recipe should contain a name, serving amount, kcal, protein, carbs, fat, cooking time, cuisine type (i.e. French, Japanese, Mexican, etc), and number of ingredients from the table that will be required to cook the recipe. Add a step-by-step cooking guide for the recipe. Avoid generic recipes like simple white rice or toast with jam that only require one or two ingredients. Return each recipe as its own JSON object following the format {'Recipe Name': name of recipe, 'ingredients': necessary ingredients with specific amount, 'cooking_guide': specific step-by-step guide for how to make the recipe, 'nutrient_info': calories, protein, carbs, fat of the recipe, 'cooking time': cooking time in minutes, 'cuisine': type of cuisine (i.e. French, Italian, Korean, Russian, etc), 'serving_amount': how many people the recipe can serve}. Make sure that every primitive value in the json object is inside a string, so that arrays are not inside strings.```


# Unsplash API (to generate Recipe Images)
## [Unsplash API](https://unsplash.com/documentation#getting-started)
- Free to make up to 50 requests per day
- Necessary since Google Gemini API cannot generate images