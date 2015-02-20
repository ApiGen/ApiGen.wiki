When you need up-to-date public docs, using ApiGen manually is not really way to go. Let's see how to automate this process.

Note: This tutorial is based on [Sharing Travis-CI generated files](http://sleepycoders.blogspot.cz/2013/03/sharing-travis-ci-generated-files.html). So if you need deeper explanation of some steps, got check it.


## 1. Create repo for Github pages

[Github Pages](https://pages.github.com/) allows us to host website in Github repository and makes it available via url. 

Let's say we want to have our api available at https://apigen.github.io/api. To do that, we create new `api` repository. Github looks for `gh-pages` branch and displays it's content if found, so we create `gh-pages` branch.


## 2. Setup access for Travis

Let's move to local repository we want to generate API for. First, we need to get token to authorize: 

```sh
curl -X POST -u <your_github_username> -H "Content-Type: application/json" -d "{\"scopes\":[\"public_repo\"],\"note\":\"token for pushing from travis\"}" https://api.github.com/authorizations
``` 

We should receive json with `token` value. Token is like password, so we need to encrypt it with travis first, before using in public scripts.

```sh
gem install travis
travis encrypt -r <user>/<repository> GH_TOKEN=<token> --add env.global
```

If you open `.travis.yml`, you'll see *secure* value was added with safely hashed token.

Now we can trigger our script. We want to run it just once for the whole build set on success, only on master, so we limit to PHP 5.6, with branch as `master` and not a pull request:

```sh
after_success:
  - if  [ $TRAVIS_PHP_VERSION = '5.6' ] && [ $TRAVIS_BRANCH = 'master' ] && [ $TRAVIS_PULL_REQUEST = 'false' ]; then sh generate-api.sh; fi
```


## 3. Finally, add script for generating 

Create `generate-api.sh` with following content:

```sh
# Get ApiGen.phar
wget http://www.apigen.org/apigen.phar

# Generate Api
php apigen.phar generate -s src -d ../gh-pages
cd ../gh-pages

# Set identity
git config --global user.email "travis@travis-ci.org"
git config --global user.name "Travis"

# Add branch
git init
git remote add origin https://${GH_TOKEN}@github.com/<user>/<repository>.git > /dev/null
git checkout -B gh-pages

# Push generated files
git add .
git commit -m "API updated"
git push origin gh-pages -fq > /dev/null
```

Note: */dev/null* is used to suppress any info output, that could reveal our token. 

And that's it. Now you API doc is available at `<yourname>.githug.io/api` up-to-date with every commit.

Pretty cool, huh?


## Performance

You can limit script running to your needs, run only when tag is added etc.
This process takes ~20 s for ApiGen/ApiGen including pushing, so it's pretty fast.


## Real use case examples

- 1. [apigen.github.io/api](https://apigen.github.io/api), that points to [ApiGen/api](https://github.com/ApiGen/api) repository.
  - You can add your domain as you can see, but that optional.
- 2. [ApiGen/ApiGen/.travis.yml](https://github.com/ApiGen/ApiGen/blob/master/.travis.yml)
- 3. [ApiGen/ApiGen/generate-api.sh](https://github.com/ApiGen/ApiGen/blob/master/generate-api.sh)
