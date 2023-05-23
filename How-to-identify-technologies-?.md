In order to provide good diagrams, we need to be able to automatically identify technologies in model elements for which a package manager (Maven, NPM, pip, whatever) is used. How to do that ?

We will conduct a serie of experiment. For each, we will use the following template.

#Experiment 1 : Gathering opinions (interviews, forums)

-> Ask devs in the agency
-> Ask people in forums, see the question below (yet to be posted)

=============================

Hello everyone !

I'm working on a maven project called [aadarchi](https://stackoverflow.com). It's a Maven archetype allowing you to easily create your agile architecture documentation using a mix of C4, Asciidoc and PlantUML.

So far it's been mostly focused on Java projects, and we're currently trying to make it work for JS, or even maybe Python.
**But there's a catch !**
In order to provide good diagrams, we need to be able to automatically identify technologies in model elements for which a package manager (Maven, NPM, pip...) is used. How to do that ?
How can we decide what is really a "technology", which deserves to be detected in a project (for example in package.json files) and used in its documentation ?
Of course, we alreay thought about "just the language and framework", but it's not that easy.

So : What are your thoughts ?

Thank you !

--> QUESTION "OFF TOPIC", immediately closed.
![image](https://github.com/Riduidel/aadarchi/assets/33100097/4348b786-326e-4ad2-aae5-dd3219669ee9)

#Experiment 2 : How does Gitlab Auto DevOps and other auto detect technologies ?

While asking to Devs on Slack, I got this answer : "You might find some answers by looking at the way Gitlab Auto DevOps or Red Hat OpenShift "auto detects" the underlying language and technologies of a project." ~S.R

https://about.gitlab.com/stages-devops-lifecycle/auto-devops/
https://techdetector.de/welcome


#Experiment 3 : 
F.M (Zenika) -> https://stackshare.io/ or maybe https://techdetector.de/welcome ??; Ask ChatGPT to list technologies ? ; Use a script to parse the site to get a list ?



===============


# Experiment name

## What do we want to validate ?

## Is there any preexisting solution or research ?

### Does this solution or research completely answers our needs ?

## How will we validate this hypothesis ?

## When is the experiment a success ?

## What are the results ?