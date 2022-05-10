# Documentation for technology decisions:  
  
## Frontend  
  
### Framework:  
* [Angular](https://angular.io/docs) is an application design framework and development platform for creating efficient and sophisticated single-page apps, and the latest version is using typescript. Our sibling team uses Angular for their application [FOM](https://github.com/bcgov/nr-fom-public) with an [initial reason](https://apps.nrs.gov.bc.ca/int/confluence/display/AR/2021-01-20+FOM+-+Forest+Operations+Map) of reusing some of the previous code. It uses the 2-way data binding which is a big advantage we love   
* [React](https://reactjs.org/docs/getting-started.html) is a JavaScript library for building user interface, which also supports the typescript. We met other teams using react and leaflet map. It's lightweight and uses [virtual dom](https://reactjs.org/docs/faq-internals.html) which makes refreshing data faster in web pages  
* [Vue.js](https://vuejs.org/guide/introduction.html) is a JavaScript framework for building user interfaces. It builds on top of standard HTML, CSS and JavaScript, and provides a declarative and component-based programming model that helps efficiently develop user interfaces.  The latest version supports typescript, and it combines the advantages of both Angular and React 

[Here](https://v2.vuejs.org/v2/guide/comparison.html?redirect=true) there is a good documentation about the comparison of the aforementioned frameworks  
  
Our decision for frontend framework is Vue.js. Vue3 combines the advantages of angular and react, also supports the features our team members like. It supports typescript, and the code style has the similarity as angular and react, which is easier for developers from different background to quickly get start. All of the three framework are good options, we select based on our preference :D 
  
### Map:  
* [Arcgis javascript api](https://developers.arcgis.com/javascript/latest/) allows us to build maps with all the features supported by Arcgis online. Our TAP data is supported by arcgis, and it doesn't need extra packages for drawing and geo searching. But we might have license issues along the way  
* [Leaflet](https://leafletjs.com) is the leading open-source JavaScript library for mobile-friendly interactive maps. We like that it's open source, and has many plugin options. The drawing and geo searching need extra packages, but could get recommendations from the [leaflet official plugin page](https://leafletjs.com/SlavaUkraini/plugins.html)  
  
Here, there is a good documentation for [map framework comparison](https://bcgov.github.io/bcwebmaps-options/). We select leaflet at his momement because it's open source and has a large community  
  
### Form:  
* [formsflow.ai](https://github.com/AOT-Technologies/forms-flow-ai) is a super powerful tool that supports form building, workflow, security and it's open source. It seems a little bit complicate to integrate with, but we could always request a demo and onboarding session with the AOT team    
* [Common Hosted Form Service (CHEFS)](https://bcgov.github.io/common-service-showcase/services/chefs.html) supports form building, easy to use and supports the form submission and review, but seems like not support file upload  
* Plain form written in vue and bootstrap, use the [html2pdf](https://ekoopmans.github.io/html2pdf.js/) node package to convert the webform to the pdf format. It works as doing a screenshot, and save it as a pdf file, so it won't display any hidden html element. It can be [converted to the format of a data url string](https://github.com/eKoopmans/html2pdf.js/issues/14), and then saved as a variable or send through email, and this is our choice   

### Email service:
* [Common Hosted Email Service (CHES)](https://bcgov.github.io/common-service-showcase/services/ches.html) provides the api for us to send email with attachments, onboarding details are documented in this [closed issue](https://github.com/bcgov/nr-old-growth/issues/35)  

### UI library:  
We use [Bootstrap](https://bootstrap-vue.org/docs) for creating UI components, it's really powerful and supports vue3 

### Promise-based HTTP Client: 
We chose [Axios](https://axios-http.com/docs/intro) as our promised-based HTTP client because it supports all browsers, automatically stringifies the data when sending requests and it is very easy to use  

### Test framework:  
Vue3 recommends [Vitest](https://vitest.dev) for unit test and [cypress](https://docs.cypress.io/guides/overview/why-cypress#In-a-nutshell) for end to end tests. They are builtin frameworks from Vue build tool - [Vite](https://vitejs.dev)


## Backend  
  
### Framework:  
We want to use a node.js backend so we only need one package manage tool. We select [NestJs](https://docs.nestjs.com), which is a framework for building efficient, scalable Node.js server-side applications. It uses progressive JavaScript, is built with and fully supports TypeScript and combines elements of OOP (Object Oriented Programming). Our sibling team uses it and we have the [Greenfield-template](https://github.com/bcgov/greenfield-template) using it. It also supports an [integration](https://docs.nestjs.com/openapi/introduction) with [OpenAPI](https://swagger.io/specification/). It also provides an integration package @nestjs/typeorm which makes the connection with database easier
  
### Api:   
We selected the [OpenAPI](https://swagger.io/specification/) as it works well with our backend framework nestjs and also allow us to try the execution and the requests through the web, which is really helpful and convenient  
  
## Database:  
PostgreSQL and PostGIS


## Issue track convention:
- Github Issue: create issues for Jira tickets in the format of "S[sprint_number]-[jira_number]: [issue name]", like "S3-FSADT1-171: data validation", and put jira ticket url in the comment  
- Branch: create two new branches for us, "sprint3-ma" and "spring3-ca", but feel like the branch name doesn't matter too much  
- Commit message: `git commit -m "[commit convention, feat/fix/debug/doc/refactor/test]/[frontend,backend,database,pipeline]: message, refs: #[github issue number]"`, like `git commit -m "feat/frontend: updated web form, refs: #35"`  
- Pull request:  
  - pull request (to dev) name in the format of "Merge [github_issue_number]: message", like "Merge #37: enable data validation"  
  - pull request (to main) name as "Merge to main: merge sprint 3"   



## Backlogs:
[ ] User login  
[ ] Add check of file size, upload loading time  
[ ] Add restriction for clicking submit button, check if all required field are entered, in correct format  
[ ] Add feedback page, show the user the form got sent out or having error what they should do  
[ ] Add some testing for both frontend and backend  
[ ] Check how to store files  
[ ] Create required tables  
[ ] Update the pipeline to create/store db data  
[ ] Format the development convention, branch name, pull request name, how to connect to jira ticket, commit message, place for learning doc  
[x] Contribute on Greenfield template to provide a sample connection between backend and database, and update our repo to match this update  
[x] Explore how to make a production deploy, we current don't have a prod namespace to play around: moved the deployment to new namespace, need to run the network policy config yaml to setup the namespace  
[x] Frontend can successfully get response from backend through api calls: added frontend urls to cors whitelist in backend to avoid the cors issue; use ConfigMap and volume mount to pass env variables to frontend as in this [pull request](https://github.com/bcgov/nr-old-growth/pull/31)  

