Imagine that you're tweaking some part of svg.js and as the responsible person you are, you made sure to run `npm test` before pushing. Unfortunately `npm test` tests the current `dist/svg.js` which only has your edits if you first did `npm run build`.

This has happen to me a couple of times and as a svg.js contributor, it's embarrassing.

Fortunately `git` has a `pre-push` hook which can save yourself from the embarrassment.

I have created a `pre-commit` hook that will build a new `dist/svg.js` and run the tests. It's developed on Ubuntu 16.04 but should work on all *nix platforms. You can disable this check with `git push --no-verify`

**[pre-commit](https://gist.github.com/dotnetCarpenter/bb6c2f040e11922cc8f81ef42a8054fd)**
```sh
#!/bin/sh

npm run build:test && npm run test:quick

# check how the test went
testCode=$?
[ "$testCode" = 0 ] || echo "Your current build does not pass our unit tests - please make them pass before you push"
# revert artifacts created during build
git reset --hard $(git log -1 --pretty=%H)
# exit with the test exit code
exit $testCode
```

A failed push looks something like this:
```sh
git push

> svg.js@2.3.6 build /home/dotnet/projects/opensource/svg.js
> gulp

[22:44:56] Using gulpfile ~/projects/opensource/svg.js/gulpfile.js
[22:44:56] Starting 'clean'...
[22:44:56] Finished 'clean' after 40 ms
[22:44:56] Starting 'unify'...
[22:44:56] Full svg.js 137.12 kB
[22:44:56] Finished 'unify' after 326 ms
[22:44:56] Starting 'minify'...
[22:44:59] Minified svg.min.js 43.09 kB
[22:44:59] Gzipped svg.min.js 11.92 kB (gzipped)
[22:44:59] Finished 'minify' after 2.86 s
[22:44:59] Starting 'default'...
[22:44:59] Finished 'default' after 109 μs

> svg.js@2.3.6 test /home/dotnet/projects/opensource/svg.js
> karma start .config/karma.conf.js --single-run

12 11 2016 22:45:02.551:INFO [karma]: Karma v1.3.0 server started at http://localhost:9876/
12 11 2016 22:45:02.558:INFO [launcher]: Launching browser Firefox with unlimited concurrency
12 11 2016 22:45:02.594:INFO [launcher]: Starting browser Firefox
12 11 2016 22:45:12.267:INFO [Firefox 49.0.0 (Ubuntu 0.0.0)]: Connected on socket /#FpWEYv-hXO7uHceOAAAA with id 12632509
Firefox 49.0.0 (Ubuntu 0.0.0) ERROR
  Error: this won't work
  at dist/svg.js:3493


npm ERR! Test failed.  See above for more details.
Your current build does not pass our unit tests - please make them pass before you push
HEAD is now at d726e14 no no no
error: failed to push some refs to 'https://github.com/dotnetCarpenter/svg.js.git'
```

## Install ##
Put [pre-commit](https://gist.github.com/dotnetCarpenter/bb6c2f040e11922cc8f81ef42a8054fd) in your local svg.js repository, in the .git/hooks folder and make it executable `sudo chmod +x .git/hooks/pre-push`.

To disable the check when you push, write `git push --no-verify`.

Happy coding - [dotnetCarpenter](/dotnetCarpenter)