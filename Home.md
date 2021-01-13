# Working with ts-packrat
Here are steps that will work to create an npm package. Call it $PACKAGE.
1. check that $PACKAGE isn't taken yet on npmjs.
1. create a general directory for your $PACKAGE code.  e.g. ~/packages/$PACKAGE-all.  Then create a global variable $CODE just to follow the instructions below: `CODE=~/packages/$PACKAGE-all/$PACKAGE`.
1. generate the package: `npm js-packrat $CODE`
1. if you are copying code from somewhere else (put it into `src/custom`) make sure to install any needed files: `cd $CODE && npm i`
1. make sure that you can build your lib correctly: `npm run build`.
1. install yalc and geenee: `npm i -g yalc geenee`
1. set up your groupings and/or types to export: `geenee settings $CODE`
1. set up yalc: `cd $CODE && yalc publish`
1. set up a separate testing app $TEST that includes $PACKAGE
1. set it up to include using yalc: `cd $TEST && yalc update $PACKAGE
1. when you make changes to $PACKAGE that you want to test, run `cd $PACKAGE && npm run build && yalc publish && cd $TEST && yalc update $PACKAGE`