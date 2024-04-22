# Power Automate
##Error Handling
In this solution, I have used multiple flows and I've set up a rather solid foundation for error handling and reporting. All flows have Try-Catch error handling and all of them call a catch flow which will gather information about the flow run and send a report of the error with flow name, error message and link to the flow run to a list of users set up in an environment variable.

##On Upsert Non-Conformity - Send Notification
This flow triggers on creation or update of Non-Conformity. It initializes variables, sets the title and body of the notification based on whether the record was update or created and sends the notification to the owner of the record with a link to the record. 

This implementation counts with the owner of the non-conformity being a user but I am able to handle this functionality for teams of users also. However, it is a bit more complicated and time-consuming, so I have decided to reduce the complexity by counting with users only. 

##GeneratePDFforBuilding
This flow triggers when an action is performed. In general I am not a fan of using a http trigger on flows because the call is not secured. Anyone knowing the URL can trigger the flow how many times they want so it is a security risk regarding DDOS attacks. If we trigger the flow on action (which is empty in this case) trigger, we can easily retrieve input parameters and have a secured way of direct triggering.

This flow retrieves data about all non-conformities concerning a building and fills in a Word template with them. Then converts this template into a PDF and sends the result PDF in an email to the user's personal email address. It could theoretically be downloaded directly into the user's system but the email seems just a bit more convenient.

Because of the limitation of my trial account (not having an Office 365 connection), I had to supplement one drive and outlook connections with my current work email.

##GetProducts_CustomConnectorDemo
Just a simple flow to showcase my ability to work with custom connectors. It only uses the mock endpoint.

#Plugins

##General setup
The plugin assembly is set up using an EntityBase class and early bound definitions which are accessible in a shared project. All plugins are of course annotated by tracing.

##NonConformityAutonumber
This plugin runs on the PreOperation stage and directly edits the update object. It is filtered on the depth of 1 and runs only on create message and PreOperation stage.

This plugin retrieves an environment variable, increments it and saves the value back into the environment variable. It uses this value as an auto number for Non-Conformity.

#Code Actions
##CopyNonConformity
The purpose of this action is to take input of ID of Non-Conformity and copy it and all its related entities only with an addition of copy in the name. Unfortunately due to it being more complicated then I've expected and due to time contraint I wasn't able to get this action running correcty. 

#Scripts
All scripts are written in JavaScript. I am using generalisation and parameters where possible. The webresources are divided into folders and managed using Webresource Manager from XRMToolBox.

##generalFunctions
This library contains 2 simple scripts to demonstrate my capability as a client-side scripts developer.
###readonlyAfterCreate
Takes executionContext and an array of fields that should be made read only if the form is not a create form. From my experience very useful for fields that should keep constant value after create. This script is triggered onLoad of building form on field Completation of Construction


