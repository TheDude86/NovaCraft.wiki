# Getting started adding new products is easy!  Here is a step by step tutorial on how to properly do so.

## First thing though, some basic jargon:
Product - A product is its own isolated component of the app that does not really interact with other components and has little to no relation with other products.  An example of a product would be the "StaffChat" product or "RTP".  Both of these could exist as their own plugin and have no relation to each other so we consider them separate "products".

Feature - A feature is a part of a product.  A feature should be a single function and be able to be defined in a short sentence.

Architecture - When referring to architecture, we are talking about existing code and design patterns that should be followed when developers add code.  

## Step 1:
Create a new package within the io.novacraft package with the name of your product.

## Step 2:
Create a model object for your product.  A model object is just a simple data model and should only hold values and no methods within the class.  Even if your product does not need a model, you will still need a model object because it is required to work properly with the code architecture. 

## Step 3:
Create a product class for your product.  Your product class will extend the 'NovacraftBaseProduct' class and implement the the abstract methods.  You can override the method 'onStart' to add a plugin manager, event manager, and a config mapper to your product.  With implementing the 'getInitialModel', you can simply return a new instance of the product's model, it will be populated in the ConfigMapper class.

## Step 4:
Getting data from the config file to your product assuming your product needs to read from a config file (Otherwise skip this step).  First, add the new parameters to the config file in the resources folder.  Next, add those parameters to the 'Config' data object.  After the 'Config' object has the parameters, you will need to update the 'parse' method in the 'InitialConfigParser' to get the data from the config file to the config object.  Now that you have 'Config' object properly updated, create a 'ConfigMapper' for your product implementing the 'ConfigMapper' interface.  You will need a class to map the config model to a custom model for your product.  In the 'ConfigMapper' class you create, update the product model with the date from the 'Config' object.  Now your product will have an updated model in your event and command manager classes.  
Once your 'ConfigMapper' is set up, you will need to add set it in your Product class using 'setConfigMapper' in the 'onStart' method.

## Step 5:
Adding commands for your product.  First you will need to create a new class extending the 'CommandManager' class.  The 'CommandManager' is used to bind 'Command' classes to specified arguments.  You will need to Override the 'addCommands' method and in that method use the 'bindCommand' method to bind specified commands to your command classes.  
For each command you create, you should create a new 'Command' class that implements the Bukkit interface 'CommandExecuter'.  It's important to make sure each command has its own class to keep the codebase organized and easy to read by other developers.  
Once your 'CommandManager' is set up, you will need to add set it in your Product class using 'setCommandManager' in the 'onStart' method.

## Step 6:
Adding event listeners for your product.  If your product requires some sort of event listeners such as when a player joins the server, leaves, dies, etc., you will need to add an 'EventManager'.  Create an event listener class for your product extending the 'EventManager' class.  This class works very similarly as the 'CommandManger' class, you will use this class to bind listeners for your product.  In the 'initListeners' method of 'EventManager', you will register event listeners.  
For each event you need to listen for, create a new 'Listener' class that implements the Bukkit interface 'Listener'.  In each class, override the event you are listening for but make sure to have listeners only override the minimum number of events you need to override to keep each class as simple as possible.
Once your 'EventManager' is set up, you will need to add set it in your Product class using 'setEventManager' in the 'onStart' method.