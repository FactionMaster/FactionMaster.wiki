# Button
## Create a button
### Basic usage
East button must extends from ``ShockedPlot7560\FactionMaster\Button\Button`` and must be initialized in the ``__construct`` function.
The necessary basic definition should follow this pattern: 
```php
public function __construct() {
     $this->setSlug(
               // The unique slug to give for this button
          )
          ->setContent(function(string $playerName) {
               // Return the name that will be displayed on the button
          })
          ->setCallable(function(\pocketmine\Player $player) {
              // Code to be performed when the button is pressed
          });
}
```
### Specific usage
#### Add permission
To allow restricted access to the button and thus display it only to the player with the necessary permission to see it, add this function to the constructor of the button class
```php
/**
 * Set the permissions needed to use and display this button
 * @param permissions The permissions needed to access it, either an integer or an array following this format: 
 *     For FactionMaster's permissions : integer representing the id of the permission
 *     For PocketMine's permissions : array : 
 *        [ 
 *             0 => ShockedPlot7560\FactionMaster\Utils\Utils::POCKETMINE_PERMISSIONS_CONSTANT, 
 *             1 => THE_POCKETMINE_PERMISSION 
 *        ]
 */
public function setPermissions(array $permissions): self;
```
#### Manager image
FactionMaster allows the developer to specify whether they want a button to display an image linked to the installed resource_pack or not.
To use this functionality, functions are provided.
``setImgPack()`` is a more specific function that will allow you to specify in a single call that the image will be searched in the resource_pack and that the path will correspond to it.
```php
/**
 * Set the image path for the button when the image option are enable
 * force the image path to be a pack path
 * @param $path The pack path to get the image
 */
public function setImgPack(string $path): self;
```
The following functions are more general because they allow greater customisation.
```php
/**
 * Set the image type to define the path
 * @param $imgType The corresponding integer in the FormAPI library
 */
public function setImgType(int $imgType): self;
```
```php
/**
 * Set the image path for the button when the image option are enable
 * @param $path The image's url or the pack path to get the image
 */
public function setImgPath(string $path): self;
``` 
## Use a button
Buttons can only be used in collections (see below for details).
When a function is registered in a collection, the corresponding function must be used to register the button so that it is taken into account.
```php
/**
 * Register a new button that will be displayed on the menu corresponding to the collection
 */
public function register(Button $button, ?int $index = null, bool $override = false): void;
```
# Collection
Collections in FactionMaster should be seen as a package that contains many items with or without permissions. This one will thus make it possible to make the bridge and the generation of what will be displayed to the player when it calls the menu which corresponds to it.
## Create a collection
First, each new collection must extend from ``ShockedPlot7560\FactionMaster\Button\Collection\Collection`` and must be initialized in the ``__construct`` function.
```php
public function __construct() {
     parent::__construct(/* The unique slug to identify the collection */);
     // more, see below
}
```
## Declare new button
The collections on FactionMaster are made up of functions that will build the menu when it is called. This allows extensions to modify the default buttons or even add new ones to the collection in specific places.
To do this, a new function must be registered using the ``registerCallable()`` method
To register a new button, put the corresponding methods inside the callable as follows 
```php
public function __construct() {
     parent::__construct(/* The unique slug to identify the collection */);
     $this->registerCallable(/* unique slug to identify your function*/, function(Player $player, UserEntity $user) {
          $this->register(
               new ButtonClass(),
               0, // [optionnal] index to place the button (0 -> first place)
               true // [optionnal] if you want to override the possible button on the specifi index given
          )
     })
}
```
## Register collection
Before they can be used, the collections will have to be intialised in the dedicated Factory so that they can be found everywhere thanks to their unique identifier.
Thus, you will have to do : 
```php
ShockedPlot7560\FactionMaster\Button\Collection\CollectionFactory::register(new CollectionClass());
```
**Warning, if you wish to register a new one within an extension, be sure to initialize it in the onEnable and not the onLoad**
## Use collection
Once the collection is initialized in the Factory, you will be able to access it via the ``ShockedPlot7560\FactionMaster\Button\Collection\CollectionFactory`` always by : 
```php
/**
 * @param string $slug The unique string id of the collection asked
 */
public static function get(string $slug): ?Collection;
```
If you want to get the menu containing the buttons from the collection, you can use ``generateButtons()`` which will generate all the buttons the player has access to.
*This part will be more detailed when the Route principle is discussed*
To obtain the result of a click on a button with a collection, all you have to do is use the ``proccess()`` function, which will calculate, from the player's permissions, which button has been clicked and then call the function defined by that button.

# Route
## Create a Route
Each route will need to implement the ``ShockedPlot7560\FactionMaster\Route\Route`` interface and for practicity extends for ``ShockedPlot7560\FactionMaster\Route\RouteBase``.
To facilitate the initialization of the routes, a function is provided to avoid having to initialize all the variables : 
```php
/**
 * Put all your __invoke parameter in this function
 */
protected function init(Player $player, UserEntity $userEntity, array $userPermissions, ?array $params = null);
```
The __invoke function is the heart of the route as it is the function that will be called every time a menu is requested. It is this function that will send the menu to the player or redirect him to another route if the permissions do not allow him to access it for example.

## Register Route
Same principle as the collection, the route has a unique identifier that will allow it to be retrieved anywhere by a Factory. It is thus necessary to initialize it in this one by this function: 
```php
ShockedPlot7560\FactionMaster\Route\RouterFactory::registerRoute(new Route());
```
**Warning, if you wish to register a new one within an extension, be sure to initialize it in the onEnable and not the onLoad**
## Use Route
If at some point you need to redirect the player to another menu, it is necessary to do the redirection correctly using this technique:
```php
ShockedPlot7560\FactionMaster\Utils\Utils::processMenu(
     ShockedPlot7560\FactionMaster\Route\RouterFactory::get(self::SLUG), // the route getting by the RouterFactory
     $player, // pocketmine\player\Player
     [
          // some parameter or null
     ]
);
```
This function will check the player's permissions before redirecting them to the specified menu.
* If the player has access to the requested menu, the corresponding route will be called with the given parameters, if any, and will generate a new Event
* If the player does not have access to the requested menu, that the permissions are not sufficient, the return menu corresponding to the specified route will be called until a menu is found that is accessible by the player.


*Documentation in progress*