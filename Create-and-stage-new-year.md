Note: Before a new year's website is created, be sure to [archive the prior year's site](https://github.com/uc-love-data-week/uc-love-data-week.github.io/wiki/Process-to-archive-prior-year).

To create and stage the files for the new year's site:

#### 1) Make a copy of current year's content in `_data/yml_YYYY`, `_includes/YYYY_includes`, `_layouts`, and `_YYYY_pages`. 

#### 2) Update `YYYY` in these new files to corresponding year.

Your changes will look something like this:

![image](https://github.com/uc-love-data-week/uc-love-data-week.github.io/assets/12926059/a2cfc247-0bea-40f7-ad64-ee16cfe23427)

#### 3) In `_config.yml` in repository home directory, add current year `_YYYY_pages` to `include` for google site verification:

![image](https://github.com/uc-love-data-week/uc-love-data-week.github.io/assets/12926059/9bd41997-867f-4db0-80df-50a23626613c)

(Note: ignore `_2016_pages` in this list. That is the original `pages` folder that came with this website template, we just haven't gotten around to deleting it.)

#### 4) The copy/paste/rename steps above will not be reflected on the actual website until `index.html` in the repo home directory is updated to the new year's layout. 

The web team can work on updating the new files until such point that the new year's website is ready to go live. Steps to take before that point:

* Any year reference in `_includes/`, `_layouts/`, and `_pages/` needs to be updated to current year. A search and replace is usually the easiest way to do this (e.g., search '2023' and replace with '2024'). 
* Year-specific information in `_data/` should be updated. Confirm or update campus contacts (listed in `contacts.yml`) and event dates for that year (`dates.yml`). 
* Create a layout option that includes 'coming soon' information and does not include the calendar. This is the layout to specify in `index.html` that will act as a placeholder until the site is fully updated with the new year's content. 
    This may include commenting out portions of the year's `header-menu.html` in `_includes/` so that workshops and calendar etc. are not available. 
    Also uncomment out line 296 in `calendar.html` in the year's `_includes/`. This will trigger placeholder text saying 'calendar coming soon'.

![image](https://github.com/uc-love-data-week/uc-love-data-week.github.io/assets/12926059/8caa1449-6cb5-4733-b457-5e567e284cab)

_Note: need to update this 'coming soon' message to directly link to our search functionality for past content, rather than just saying 'check out past content'._

