#  `books` _collection_
  * #### `featured` _boolean_
  * #### `volumeInfo` _map_
    * #### `authors` _array_ of _string_
    * #### `authorsQuery` _array_ of _string_
    * #### `description` _string_
    * #### `genres` _array_ of _string_
    * #### `genresQuery` _array_ of _string_
    * #### `image` _string_
    * #### `isbn10` _string_
    * #### `isbn13` _string_
    * #### `grades` _map_
        * #### `grade0` _boolean_
        * #### `grade1` _boolean_
        * #### `grade2` _boolean_
        * #### `grade3` _boolean_
        * #### `grade4` _boolean_
        * #### `grade5` _boolean_
        * #### `grade6` _boolean_
        * #### `grade7` _boolean_
        * #### `grade8` _boolean_
        * #### `grade9` _boolean_
        * #### `grade10` _boolean_
        * #### `grade11` _boolean_
        * #### `grade12` _boolean_
        * #### `grade13` _boolean_
    * #### `subtitle` _string_
    * #### `title` _string_
    * #### `titleQuery` _array_ of _string_
  * #### `copies` _array_ of _map_
    *
      * #### `id` _number_
      * #### `condition` _number_
      * #### `lastCheckout` _map_
        * #### `ref` _reference_
        * #### `userRef` _reference_
        * #### `timeout` _timestamp_
        * #### `timein` _timestamp_
      * #### `isAvailable` _boolean_
  * #### `copyIDs` _array_ of _number_

***
#  `books` _collection_ **example**
  * #### `featured` _boolean_
  * #### `volumeInfo` _map_
    * #### `authors` _array_ of _string_
    * #### `authorsQuery` _array_ of _string_
    * #### `description` _string_
    * #### `genres` _array_ of _string_
    * #### `genresQuery` _array_ of _string_
    * #### `image` _string_
    * #### `isbn10` _string_
    * #### `isbn13` _string_
    * #### `grades` _map_
        * #### `<0` _boolean_
        * #### `1` _boolean_
        * #### `2` _boolean_
        * #### `3` _boolean_
        * #### `4` _boolean_
        * #### `5` _boolean_
        * #### `6` _boolean_
        * #### `7` _boolean_
        * #### `8` _boolean_
        * #### `9` _boolean_
        * #### `10` _boolean_
        * #### `11` _boolean_
        * #### `12` _boolean_
        * #### `>12` _boolean_
    * #### `subtitle` _string_
    * #### `title` _string_
    * #### `titleQuery` _array_ of _string_
  * #### `copies` _array_ of _map_
    *
      * #### `id` _number_
      * #### `condition` _number_
      * #### `lastCheckout` _map_
        * #### `ref` _reference_
        * #### `userRef` _reference_
        * #### `timeout` _timestamp_
        * #### `timein` _timestamp_
      * #### `isAvailable` _boolean_
  * #### `copyIDs` _array_ of _number_
