An overview of how website components fit together.

There are four main categories of folders: pages, data, includes, and layouts.

#### _data

The [`_data`](https://github.com/uc-love-data-week/uc-love-data-week.github.io/tree/main/_data) folder contains sub-folders for each year. Each year's sub-folder contains .yml files specifying content for: participating campuses, campus contacts, event dates, workshop types, and workshop details.

The .yml files are arguably the most important part of the website. All other folders lay out how the website looks, functions, and fits together, but the .yml files in `_data` are what actually contain the content specific to the event.

Things to know about these .yml files, with examples linked from 2024 files:

* For [`campuses.yml`](https://github.com/uc-love-data-week/uc-love-data-week.github.io/blob/main/_data/yml_2024/campuses.yml), images as specified in the `image` field should correspond to the relative path to the associated image in `assets/img`. The `p-campus` field specifies whether the campus will show on the front page for participating campus.
* For [`contacts.yml`](https://github.com/uc-love-data-week/uc-love-data-week.github.io/blob/main/_data/yml_2024/contacts.yml), emails have `&lt;at&gt;` instead of `@`. This is fine.
* For [`workshop_type.yml`](https://github.com/uc-love-data-week/uc-love-data-week.github.io/blob/main/_data/yml_2024/workshop_type.yml), the `type_color` field is blank; that is fine.
* For [`workshops.yml`](https://github.com/uc-love-data-week/uc-love-data-week.github.io/blob/main/_data/yml_2024/workshops.yml)
    - the `img` field should be the name of the associated image from `assets/img`. This does _not_ need the relative path, just the file name of the image.
    - all `name` fields should be unique for that year's .yml file
    - the `org` field under `speakers` should match the org abbreviation as specified in `campuses.yml`
    - The fields for `description`, `registration-page`, `recording`, and `slides` will default to 'coming soon' text if fields are left blank.


Other folders and content of note:

##### assets

The [`assets/img`](https://github.com/uc-love-data-week/uc-love-data-week.github.io/tree/main/assets/img) folder contains images used on the website. The home of this folder contains the UC Love Data Week logo images, `campuses/` contains campus logos/branding, and `workshops/` contains images associated with specific workshops. Images in `workshops/` are re-used when possible (for instance, for workshops about Tableau, Python, Wikidata, etc. we have existing images we can use) and new images are added when needed.

##### css

The [`css`](https://github.com/uc-love-data-week/uc-love-data-week.github.io/tree/main/css) folder contains css files. These mostly don't need to be updated unless there is a big change in how the website looks. The two sub-folders that are most relevant are `calendar-style.css` which specifies how the calendar looks (color, font, alignment, width, etc.) and `search/` which contains code for the 'search' box and response formatting on the website.

##### utilities and feeds

The [`_utilities`](https://github.com/uc-love-data-week/uc-love-data-week.github.io/tree/main/_utilities) and [`feeds`](https://github.com/uc-love-data-week/uc-love-data-week.github.io/tree/main/feeds) folders are related to the search functionality. 

The `_utilities` folder contains Python code `feedbuilder.py` to aggregate workshop descriptions from current and prior Love Data Week events. It publishes these descriptions in a public, machine-readable feed. 

The `feeds` folder contains output from `feedbuilder.py` in `_utilities`. The feed is available in two formats, XML and JSON. During the [process of archiving the previous year](https://github.com/uc-love-data-week/uc-love-data-week.github.io/wiki/Process-to-archive-prior-year), these files should be updated by running `feedbuilder.py`.