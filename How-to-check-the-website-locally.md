The UC Love Data Week website is a repository on GitHub, published using GitHub Pages.  GitHub Pages are powered by [Jekyll](https://jekyllrb.com/), a static site generator.  Changes to the website should be checked locally before being pushed live.  This requires installing Jekyll locally, which in turn requires Ruby v 2.5.0 or higher, RubyGems, and GCC & Make.

Individual OS instructions to install Jekyll and its requirements should be linked from https://jekyllrb.com/docs/installation/

We recommend git-bash ([installation instructions](https://carpentries.github.io/workshop-template/#shell)) if you are on Windows and do not have a Windows Subsystem for Linux distribution installed (or do not understand the last half of this sentence).  If you're using git-bash, when during the Ruby installation process, choose to install the MSYS2 toolchain. On the last step of the installation screen, make sure that “Run ‘ridk install’” is checked. This will bring a terminal window with 3 options, press “Enter” (for the default installation). After this step completes, you’ll be prompted again, and press “Enter” again (for the default option). Once the installation is complete, restart your system.

When you're finished installing Jekyll and Bundler using `gem install jekyll bundler`, check that Jekyll has been installed correctly executing `jekyll -v`.  

There is no gemfile, but it requires `jekyll-sitemap`.  Run on the command line `gem install jekyll-sitemap` to install.  

To build the website locally, open a new command prompt window (terminal, git-bash, etc), navigate to the local uc-love-data-week repository, then execute `jekyll serve`.
