# Button
## Create a button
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
Additional functions are available to create your buttons
```php
/**
 * Set the permissions needed to use and display this button
 * @param permissions The permissions needed to access it, either an integer or an array following this format: 
 *     For FactionMaster's permissions : integer representing the id of the permission
 *     For PocketMine's permissions : array : 
 * [ 0 => ShockedPlot7560\FactionMaster\Utils\Utils::POCKETMINE_PERMISSIONS_CONSTANT, 1 => THE_POCKETMINE_PERMISSION ]
 */
public function setPermissions(array $permissions): self;
```
Image management : 
```php
/**
 * Set the image path for the button when the image option are enable
 * @param $path The image's url or the pack path to get the image
 */
public function setImgPath(string $path): self;
``` 
```php
/**
 * Set the image path for the button when the image option are enable
 * force the image path to be a pack path
 * @param $path The pack path to get the image
 */
public function setImgPack(string $path): self;
```
```php
/**
 * Set the image type to define the path
 * @param $imgType The corresponding integer in the FormAPI library
 */
public function setImgType(int $imgType): self;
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

*Documentation in progress*