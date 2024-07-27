`PasswordShaker` is a class implementing some routine tasks related to one-way password encryption.

```js
const {PasswordShaker} = require ('pwd-shaker')

const shaker = new PasswordShaker ({
  // order     : ['pepper', 'salt', 'pwd'],
  // algorithm : 'sha256',
  // encoding  : 'hex',
})

shaker.pepper = 'Kampot'

const pwd  = //...
const salt = shaker.sprinkle (32), 
const hash = shaker.cook (pwd, salt)

//..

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
| `path` | | The absolute path to the [pepper](https://en.wikipedia.org/wiki/Pepper_(cryptography)) file
| `algorithm` | 'sha256' | the argument for [createHash](https://nodejs.org/docs/latest/api/crypto.html#cryptocreatehashalgorithm-options)
| `encoding` | 'hex' | how binary data is represented in strings

# Computed property
## `pepper`
The getter of this property reads the file at `path` (without any caching) and returns its content as a `Buffer` instance.

It may be overridden in descendants to provide other sources for `pepper` values.

# Methods
## `cook (raw, salt)`
Computes the hash of the concatenation of `pepper`, `salt` and `raw` according to `algorithm` and returns it as a string using the `encoding`.

## `test (hash, raw, salt)`
Compares `hash` to the result of `cook (raw, salt)` using [crypto.timingSafeEqual](https://nodejs.org/docs/latest/api/crypto.html#crypto_crypto_timingsafeequal_a_b).

## `sprinkle (amount)`
Generates `amount` random bytes and returns them as a string using the `encoding`.