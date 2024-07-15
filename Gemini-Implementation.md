N8N does not have Google Gemini's API connection as of yet, therefore in order to connect to Gemini HTTP request method is possible. Gemini itself has an issue where the json output it provides can be quite inconsistent in terms of generating a json object. In order to deal with Gemini's outputs the following prompt message at the end must be written:

"Make sure that every primitive value in the json object is inside a string, so that arrays are not inside strings."

The json object has been generated without syntactic issues. It's possible to make another Gemini API request within the pipeline to clean up the json output in case it needs to be cleaned up.