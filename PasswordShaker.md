`PasswordShaker` is a class implementing some routine tasks related to one-way password encryption.

```js
const {PasswordShaker} = require ('pwd-shaker')

const shaker = new PasswordShaker ({
  // order     : ['pepper', 'salt', 'pwd'],
  // algorithm : 'sha256',
  // encoding  : 'hex',
})

shaker.pepper = 'Kampot'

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

# Constructor 
The only parameter is the bag of options (see below).
## Options
| Name  | Default | Description
| ----------| --| -------- | 
| `order` | ['pepper', 'salt', 'pwd'] | The order in which the components are fed to [hash.update](https://nodejs.org/api/crypto.html#hashupdatedata-inputencoding)
| `algorithm` | 'sha256' | the argument for [createHash](https://nodejs.org/docs/latest/api/crypto.html#cryptocreatehashalgorithm-options)
| `encoding` | 'hex' | how binary data is represented in strings

# Properties
## `pepper`
The constant used with every call for `cook()` if mentioned in `order`.

# Methods
## `cook (raw, salt)`
Creates the hash of according to `algorithm`, [update](https://nodejs.org/api/crypto.html#hashupdatedata-inputencoding)s it following the `order` and returns its digest as a string using the `encoding`.

## `test (hash, raw, salt)`
Compares `hash` to the result of `cook (raw, salt)` using [crypto.timingSafeEqual](https://nodejs.org/docs/latest/api/crypto.html#crypto_crypto_timingsafeequal_a_b).

## `sprinkle (amount)`
Generates `amount` random bytes and returns them as a string using the `encoding`.