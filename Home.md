# Working with ts-packrat
Here are steps that will work to create an npm package. Call it $PACKAGE.

## Create the Package
1. check that $PACKAGE isn't taken yet on npmjs.
1. create a general directory for your $PACKAGE code.  e.g. ~/packages/$PACKAGE-all.  Then create a global variable $CODE just to follow the instructions below: `CODE=~/packages/$PACKAGE-all/$PACKAGE`.
1. generate the package: `npm js-packrat $CODE`

## Add Code
1. install geenee: `npm i -g yalc geenee`
1. set up your groupings and/or types to export: `geenee settings $CODE`
1. create (in `src/custom` or in the `helper` section for your grouping files) any code needed
1. make sure that you can build your lib correctly: `npm run build`.

## Copying over Code
1. if you are copying code from somewhere else, put it into `src/custom`.
1. Try `depcheck` to see whether the copied code results in your needing to install packages. 
1. remember to run install if you manually insert any dependencies intoyour package json: `cd $CODE && npm i`

## Running
One difference between a package and front end code or a cli is that you need a consumer of the package to run it.  If you like, you can use [yalc](https://www.npmjs.com/package/yalc) as a replacement for the [npm symlinks](https://docs.npmjs.com/cli/v6/commands/npm-link) proposed below.
1. make sure your code compiles: `cd $CODE && npm run build`.
1. link locally: `cd $CODE && npm link`
1. set up a separate testing app $TEST that includes $PACKAGE.   That could be as simple as: 
    1.  create a directory $TEST
    1.  create a package.json file: `cd $TEST && npm init -y`
    1.  link to $PACKAGE: `cd $TEST && npm link $PACKAGE`
    1.  create a file $TEST/index.ts that imports a grouping or type to test and does something that gets printed with `console.log`
    1.  run `tsc $TEST/index.ts` to confirm that it's working

## Publishing
1. create the GitHub repo `<yourUserName>/$PACKAGE`
1. modify your `README.md` file to explain usage
1. commit to git, push a branch, merge to main (whatever process you prefer with CI etc.)
1. checkout main branch, pull and then publish: `cd $CODE && git checkout main && git pull && npm publish`