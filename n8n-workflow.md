We plan to use [n8n](https://n8n.io/features/) open source workflow automation framework to power the integration to get a recipe from different sources where users keep their fridge or pantry inventory, such as Google Keep.

We will leverage [existing instance](https://github.com/nicmart-dev/linguistnow/wiki/Deploy-app-to-production#install-n8n-docker-container-on-nas) on Synology, living in Docker container at https://n8n.nicmart.synology.me/ and learnings from a [past project](https://github.com/nicmart-dev/linguistnow/wiki/n8n-workflow-integration) 

# Project Setup

Set up n8n workflow by creating a project _Feed Me Now_

# Git

Set up Git source control as a [single workflow instance](https://docs.n8n.io/source-control-environments/).

<img width="351" alt="image" src="https://github.com/nicmart-dev/feedmenow/assets/10499747/ada54c08-3efa-4dc2-b914-dc32a49922aa">

Pushed initial commit using: 

<img width="149" alt="image" src="https://github.com/nicmart-dev/feedmenow/assets/10499747/253b13c8-4aca-4295-96ab-cfb0d446be96">


This created three folders:

<img width="443" alt="image" src="https://github.com/nicmart-dev/feedmenow/assets/10499747/106e2c85-1f72-45f3-8c91-cfbfb74c7d2f">

Note: n8n [commits](https://docs.n8n.io/source-control-environments/using/push-pull/#send-your-work-to-git) the following to Git:
* Workflows, including their tags and the email address of the workflow owner. You can choose which workflows to push.
* Credential stubs (ID, name, type) After testing, sensitive information like API key does not get saved
* Variable stubs (ID and name)
* Projects
