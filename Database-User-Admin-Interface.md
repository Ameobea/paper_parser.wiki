# Database User/Admin Interface

## Main Goals
The purpose of the database is to hold data about networks and their attributes.  Its main use case will be for researchers or professionals to share information they gather through their studies and provide an open source of data for researchers to draw upon.  

## Admin Interface
The Admin Interface will have the purpose of managing, monitoring, and maintaining the database.  It should be protected behind authentication/obfuscation in order to keep it off-limits to all but trusted administrators.  

### Monitoring
Funcionality should exist to monitor the performance of the database as well as the ways in which it is utilized by users.  These can be analytics and load-monitoring to determine the most heavily loaded features of the application or more general traffic counting and analysis.  

## Management / Maintenance
The Admin Interface should also have the ability to control the database and keep some level of contorl over its functioning.  For example, IP filtering or black/whitelisting could be a beneficial tool, or something along the lines of a site-wide banner that can be configured via web interface etc.

## User Interface
The user interface is the public portal through which users interact with and view the database.  It will almost certainly take the from of a web interface allowing remote access to the database through a controlled environment.  

### Search functionality
A key part of the application's funcionality will be the ability to search for and match networks that meet certain criteria or are similar to other networks.  This will likely form the key service for the application and become the source of the greatest source of load and activity.  

#### Keyword-Based or Category-Based Searches
It is likely that a basic search functionality to find and retrieve networks that match a certain or set of criteria will be an extremely useful facet the application.  

This search could function by allowing users to enter a network attirbute and define an acceptable range of properties to search for.  The idea of a stock screener, such as the one here (https://www.google.com/finance/stockscreener) was an idea that came to mind for me.  

Small visualizations or indicators on the data input screen could be a nice addition to provide users with instant feedback as they enter data in; making at least this section of the site dynamic seems like a solid choice.

#### Similarity or Heuristic Searches
Since a large part of this project's goal is to catalogue and correlate different properties of networks, having the ability to find networks that share properties or characteristics with each other may be a very useful tool to include.  

Users could either fill out a form with information about a particular network or select a pre-existing network that already is saved to the database.  The search algorithm would then search through the database and find any networks that are similar in some (possibly configurable) fashion to the supplied network and report the results to the user.  

I addition to finding similar networks, perhaps the database could also draw conclusions based on its findings and use data learned from the other networks in the database to make inferences as to unknown properties of the supplied networks.  