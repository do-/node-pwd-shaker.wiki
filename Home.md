`pwd-shaker` is a node.js library simpifying some routine tasks related to one-way password encryption (hash computing).

It is totally based on the standard [crypto](https://nodejs.org/api/crypto.html) module and use no external dependencies.

As the basic feature here is to apply so called [_salt_](https://en.wikipedia.org/wiki/Salt_(cryptography)) and [_pepper_](https://en.wikipedia.org/wiki/Pepper_(cryptography)), it's named after the corresponding [condiment dispensers](https://en.wikipedia.org/wiki/Salt_and_pepper_shakers).

The library features two classes:
* [PasswordShaker](https://github.com/do-/node-pwd-shaker/wiki/PasswordShaker) implementing basic functionality;
* [PasswordShakerFile](https://github.com/do-/node-pwd-shaker/wiki/PasswordShakerFile), the derived class with `pepper` read from a file instead of RAM.

