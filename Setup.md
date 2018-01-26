# Setting up Cryptographon

## For coding

### Repository

First up fork this repository:

- Create your own [Github account](https://github.com/) (if you don't have one already)
- Go to https://github.com/avastmick/cryptographon
- Top right of the page, click 'Fork' and it will create a version of the repository under your account

![Fork](imgs/Fork.png)

Now clone your new repo locally

![Clone](imgs/Clone.png)

Copy the URL and on your machine run:

```bash
git clone <YOUR-URL>
```


### CI and Code Coverage

You need to set up accounts on:

- [CircleCI](https://circleci.com)
- [CodeCov.io](https://codecov.io)

To run the tests and see if you have retained the code coverage ``>95%`` you need to change the CodeCov.io token in the ``.circleci/config.yml``

![CodeCov Config](imgs/CodeCov.png)

When you've set up your Codecov.io account and linked your Fork of ``Cryptographon`` you will be provided a new token, paste it in, replacing the ``upstream`` value that is there.


## For learning

The best way to do this is to use releases - you don't really want the code, you just want to use the code, right?

See the [Releases](https://github.com/avastmick/cryptographon/releases) page. Please be patient and the site is new and not fully bedded in yet.

The instructions for use will be in the [docs page](https://avastmick.github.io/cryptographon/)