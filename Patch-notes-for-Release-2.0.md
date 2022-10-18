# Release 2.0
- Release date: 18 October 2022
- Contributors:
  - Jiazhi Zhou
  - Karan Thakur
  - Michael McCormack
  - Ou-An Chuang
  - Patrick Oliver
  - Samantha Mebius

# Features
## New Functionality
* Added ability to edit shopping list title, description and items ([#112](https://github.com/SE310-Team1/ShoppIt/issues/112))
* Added button to toggle between application themes ([#108](https://github.com/SE310-Team1/ShoppIt/issues/108))
* Display shopping list title and description (on hover) to Main scene ([#110](https://github.com/SE310-Team1/ShoppIt/issues/110))

## Appearance
* Alphabetical ordering when adding and searching for items ([#115](https://github.com/SE310-Team1/ShoppIt/issues/115))
* Added cropped images to food list items ([#127](https://github.com/SE310-Team1/ShoppIt/issues/127) [#120](https://github.com/SE310-Team1/ShoppIt/issues/120))
* Improved appearance of food list card view ([#111](https://github.com/SE310-Team1/ShoppIt/issues/111))
* Improved the displaying of shopping lists on the main scene ([#110](https://github.com/SE310-Team1/ShoppIt/issues/110))

# Bug fixes
* [Fixed inability to access list from Main scene](https://github.com/SE310-Team1/ShoppIt/issues/123)
* [Fixed title and description being reset upon navigating away from NewList scene](https://github.com/SE310-Team1/ShoppIt/issues/129)
* [Fixed title and description not being shown in IndividualList scene](https://github.com/SE310-Team1/ShoppIt/issues/128)

# Refactor
## List model refactor
We decided to refactor how shopping list information was represented in the application. A new shopping list model class was created to replace the old method of storing lists, which made lists easier to understand and use. Previously, lists were stored as IDs, which were attached to each item. This meant that in order to add a FoodItem to a list, we needed to create a new Item object and add a reference to both the FoodItem and the ListId into this new Item (displayed below).

![image](https://user-images.githubusercontent.com/79772678/195969003-70fa83b2-9631-48a2-a221-be4aa221fe59.png)

Our refactor adds a new shopping list model class that replaces the old Item class. The ShoppingList model stores a set of all of the items that are on the list. Each new list has a unique ID. This removes the need for a list ID as it stores references to each FoodItem in a centralised set. These ShoppingLists are stored in their own table in the database. (Above  list image is displayed using the new implementation below image).

![image](https://user-images.githubusercontent.com/79772678/195970222-e416f539-678f-4846-a801-10376efbb2f1.png)

This refactor makes working with shopping lists and retrieving lists from the database more understandable. Instead of having to retrieve items from the database and check their list ID to get the different lists, we can retrieve all shopping lists using JPQL. The refactor has made the representation of lists more intuitive, making them easier to understand and thus maintain. 

## JPQL query methods in DatabaseManager

We identified the methods for handling JPQL queries in the DatabaseManager class as a potential module to refactor. All queries were initially handled by a single getFromDatabase method in the DatabaseManager in which the JPQL query string is passed in. This meant other classes needed to define the queries themselves, increasing the likelihood of developer errors and reducing maintainability.

In our refactor, we added two methods for retrieving tables and attributes for model classes.  By adding methods each responsible for retrieving certain database information (e.g: table or attribute), we were able to limit direct access to the database and encourage other classes to use the provided methods. This resolves the problem detailed above and was implemented in [PR #104](https://github.com/SE310-Team1/ShoppIt/pull/104). Additionally, this also allows us to add more types of queries classes may use. This was demonstrated in [PR #116](https://github.com/SE310-Team1/ShoppIt/pull/116) by adding the getTableSorted method to return a sorted list of items.

### CSS properties migrated to single stylesheet

Prior to this release, all CSS properties had been individually defined in the FXML files for each scene. This meant that for a change to be made in say, the main theme colour across the application, each element would need to be individually modified. Now, these properties have been migrated to a single CSS stylesheet with variables like colours defined as constants. This way, design changes can be made efficiently across the application and new scenes are given inherent styling.