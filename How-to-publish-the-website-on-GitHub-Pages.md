0. Make sure that `master` and `gh-pages` branches in your fork are even with upstream.
   Checkout `master`
1. `gulp build-website-production`
2. `git checkout gh-pages`
3. copy `/site/deploy/**/*` to the root directory
4. stage, commit, push, pull request