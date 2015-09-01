# node-conoha-api
This document was written for contributors.

## Setup
1 . fork **node-conoha-api** repository  
2 . clone to your local directory
```
$ git clone git@github.com:<your-usename>/node-conoha-api.git
```
3 . install modules
```
$ cd node-conoha-api
$ npm install
```

## TEST environment
node-conoha-api uses [nock](https://github.com/pgte/nock) to create mock.
The http response cache is stored in **tests/fixture** directory.

- TravisCI
https://travis-ci.org/imkitchen/node-conoha-api