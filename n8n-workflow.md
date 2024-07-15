We plan to use [n8n](https://n8n.io/features/) open source workflow automation framework to power the integration to get a recipe from different sources where users keep their fridge or pantry inventory, such as Google Keep.

We will leverage [existing instance](https://github.com/nicmart-dev/linguistnow/wiki/Deploy-app-to-production#install-n8n-docker-container-on-nas) on Synology, living in Docker container at https://n8n.nicmart.synology.me/ and learnings from a [past project](https://github.com/nicmart-dev/linguistnow/wiki/n8n-workflow-integration) 

# Project Setup

Set up n8n workflow by creating a project _Feed Me Now_

# Git setup

Set up Git source control as a [single workflow instance](https://docs.n8n.io/source-control-environments/).

<img width="351" alt="image" src="https://github.com/nicmart-dev/feedmenow/assets/10499747/ada54c08-3efa-4dc2-b914-dc32a49922aa">

Pushed initial commit. This created three folders:

<img width="443" alt="image" src="https://github.com/nicmart-dev/feedmenow/assets/10499747/106e2c85-1f72-45f3-8c91-cfbfb74c7d2f">

Note: n8n [commits](https://docs.n8n.io/source-control-environments/using/push-pull/#send-your-work-to-git) the following to Git:
* Workflows, including their tags and the email address of the workflow owner. You can choose which workflows to push.
* Credential stubs (ID, name, type) After testing, sensitive information like API key does not get saved
* Variable stubs (ID and name)
* Projects

# Reference

## How to Git commit from n8n

1. Click on Push option in context menu option in the workflow instance:

<img width="130" alt="image" src="https://github.com/nicmart-dev/feedmenow/assets/10499747/6360caa8-e527-4751-a9e5-5d788756bc0c">

Or using in menu bar:

<img width="149" alt="image" src="https://github.com/nicmart-dev/feedmenow/assets/10499747/253b13c8-4aca-4295-96ab-cfb0d446be96">

2. Select workflow, enter commit message, and click Commit and push:

<img width="382" alt="image" src="https://github.com/nicmart-dev/feedmenow/assets/10499747/eb94378b-bbdc-46f2-90c4-2ab5b7ba1abe">

3. Notice the changes show up as a new commit eg. https://github.com/nicmart-dev/feedmenow/commit/88a21fc8127bda7730b03a6ce980f4b366139cd8

# Gemini API Implementation

N8N does not have Google Gemini's API connection as of yet, therefore in order to connect to Gemini HTTP request method is possible. Gemini itself has an issue where the json output it provides can be quite inconsistent in terms of generating a json object. In order to deal with Gemini's outputs the following prompt message at the end must be written:

"Make sure that every primitive value in the json object is inside a string, so that arrays are not inside strings."

The json object has been generated without syntactic issues. It's possible to make another Gemini API request within the pipeline to clean up the json output in case it needs to be cleaned up.
