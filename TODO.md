# Project Tasks and (Roadmap)

## Features

- [ ] Create a web page where the examples can be run:
  - [X] Using something like [Trinket.io](https://trinket.io/python/6569723a94), or using
  - [ ] [Rust Playground](https://play.rust-lang.org/)
- [ ] Move CI provider - rationale: easier and more documented means of application build for platform releases. CircleCi seems to lack the easy means of creating platform releases (Linux, Windows, MacOS etc.).
  - [ ] [Travis-CI](https://travis-ci.org/) for Linux and MacOS
  - [ ] [AppVeyor](https://www.appveyor.com/) for Windows binary builds
- [ ] Create cartoons to help explain what's happening.
- [ ] Create a glossary of terms
- [ ] Website, including embedded usage for `cipher-one` and `cipher-two`
  - [ ] Probably look at using [Hugo](https://gohugo.io) for initial iteration, then move to something like:
  - [ ] [Rocket](https://rocket.rs)
- [ ] Mobile app

## Project guts

### Simple substitution cipher

- [X] Cipher-one. A simple substitution cipher using a secret that encodes or decodes a text message as numbers (the girl's original)
  - [ ] More detail on what is wrong with this - lack of secrecy
- [X] Cipher-two. A simple cipher that allows secret sharing between discrete parties, i.e. solves the most glaring problem of Cipher-one
- [ ] Cipher-three. A complete text lexicon, including special characters, numbers etc.
  - [ ] Now we have a means to create a full text, but the problems are it is crackable
- [ ] Look at how breakable the Cipher-three code is. Let's break it!
  - [ ] Create a script that looks at the cipher-text finger-print

### The Caesar Cipher

- [ ] The [Caesar Cipher](https://en.wikipedia.org/wiki/Caesar_cipher) - the historical code that was used for hundreds of years, broken due to language frequency
  - [ ] Create a game to reproduce - a simple cardboard wheel that shifts the lexicon
  - [ ] How about making this in HTML5
- [ ] Let's break it. The same issues exist for the `Cipher-three` code

### Unbreakable codes

- [ ] How to create a [one-time pad](https://en.wikipedia.org/wiki/One-time_pad) - practically unbreakable, but how to share the secret key?
- [ ] Cipher-four. An implementation of the `one-time pad`

### Public / private keys

- [ ] Cipher-five. Look at how shareable the keycode is for `cipher-four`.
- [ ] Cipher-six. Public-private key encryption

### Optimisation and the future... who knows

- [ ] Speed comparisons
- [ ] Different algortithms
- [ ] Quantum proof algorithms
