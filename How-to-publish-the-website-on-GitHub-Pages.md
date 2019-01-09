You will need to [install Ruby](https://www.ruby-lang.org/en/documentation/installation/) and the following gems.

```sh
gem install jekyll htmlentities sanitize redcarpet jekyll-sitemap jekyll-redirect-from
```
To install Ruby, you may need to install the MSIS2 component and run `ridk install` (see https://github.com/oneclick/rubyinstaller2#the-ridk-command).

After that, you are ready to build the website.

0. Make sure that `master` and `gh-pages` branches in your fork are even with upstream.
   Checkout `master`
1. `gulp build-website-production`
2. `git checkout gh-pages`
3. copy `/site/deploy/**/*` to the root directory replacing all files
4. stage, commit, push, pull request

After the website is pushed to your fork, you can preview it at https://yourname.github.io/testcafe before merging the pull request