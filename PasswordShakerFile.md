`PasswordShakerFile` is the [PasswordShaker](https://github.com/do-/node-pwd-shaker/wiki/PasswordShaker) descendant implementing the `pepper` computed property reading the file by the `path` set by the constructor.

```js
const {PasswordShakerFile} = require ('pwd-shaker')

const shaker = new PasswordShakerFile ({
  path         : '/etc/this_information_system/secret_pepper',
  // order     : ['pepper', 'salt', 'pwd'],
  // algorithm : 'sha256',
  // encoding  : 'hex',
})

const {login, pwd} = //...available from input
const salt = shaker.sprinkle (32)
const hash = shaker.cook (pwd, salt)
// store login+hash+salt instead of login+pwd

//...then...

const {login, pwd} = //...available from input
const {hash, salt} = //...fetch by login
if (shaker.test (hash, pwd, salt)) {
  // auth OK
}
else {
  // kick out
}

```