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

- [X] Cipher-one. A simple cipher using a secret that encodes or decodes a message
- [X] Cipher-two. A simple cipher that allows secret sharing between discrete parties, i.e. solves the most glaring problem of Cipher-one
- [ ] Cipher-three. A complete text lexicon, including special characters, numbers etc.
- [ ] Cipher-four. Look at how breakable the Cipher-three code is.
- [ ] Cipher-five. Look at how shareable the keycode is for cipher-four.
- [ ] Cipher-six. Public-private key encryption
- [ ] Speed comparisons
- [ ] Different algortithms
- [ ] Quantum proof algorithms
