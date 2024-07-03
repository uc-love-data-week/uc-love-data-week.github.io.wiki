An overview of how website components fit together.

Other folders and content of note:

##### assets

The [`assets/img`](https://github.com/uc-love-data-week/uc-love-data-week.github.io/tree/main/assets/img) folder contains images used on the website. The home of this folder contains the UC Love Data Week logo images, `campuses/` contains campus logos/branding, and `workshops/` contains images associated with specific workshops. Images in `workshops/` are re-used when possible (for instance, for workshops about Tableau, Python, Wikidata, etc. we have existing images we can use) and new images are added when needed.

##### css

The [`css`](https://github.com/uc-love-data-week/uc-love-data-week.github.io/tree/main/css) folder contains css files. These mostly don't need to be updated unless there is a big change in how the website looks. The two sub-folders that are most relevant are `calendar-style.css` which specifies how the calendar looks (color, font, alignment, width, etc.) and `search/` which contains code for the 'search' box and response formatting on the website.

##### utilities and feeds

The [`_utilities`](https://github.com/uc-love-data-week/uc-love-data-week.github.io/tree/main/_utilities) and [`feeds`](https://github.com/uc-love-data-week/uc-love-data-week.github.io/tree/main/feeds) folders are related to the search functionality. 

The `_utilities` folder contains Python code `feedbuilder.py` to aggregate workshop descriptions from current and prior Love Data Week events. It publishes these descriptions in a public, machine-readable feed. 

The `feeds` folder contains output from `feedbuilder.py` in `_utilities`. The feed is available in two formats, XML and JSON. During the [process of archiving the previous year](https://github.com/uc-love-data-week/uc-love-data-week.github.io/wiki/Process-to-archive-prior-year), these files should be updated by running `feedbuilder.py`.