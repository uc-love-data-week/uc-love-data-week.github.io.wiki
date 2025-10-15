Note: Before a new year's website is created, be sure to [archive the prior year's site](https://github.com/uc-love-data-week/uc-love-data-week.github.io/wiki/Process-to-archive-prior-year).

To create and stage the files for the new year's site:

#### 1) Make a copy of current year's content in `_data/yml_YYYY`, `_includes/YYYY_includes`, `_layouts`, and `_YYYY_pages`. 

#### 2) Update `YYYY` in these new file names _and_ the file contents to corresponding year.

Your changes will look something like this:

![image](https://github.com/uc-love-data-week/uc-love-data-week.github.io/assets/12926059/a2cfc247-0bea-40f7-ad64-ee16cfe23427)

* Any year reference in `_includes/`, `_layouts/`, and `_pages/` needs to be updated to current year. A search and replace is usually the easiest way to do this (e.g., search '2023' and replace with '2024'). 
* Year-specific [information in `_data`](https://github.com/uc-love-data-week/uc-love-data-week.github.io/wiki/How-website-components-fit-together#_data) should be updated. Confirm or update campus contacts (listed in `contacts.yml`) and event dates for that year (`dates.yml`). 
* Double check for any year-specific links in the `YYYY_includes` files noted above.

#### 4) Set up interim layout

* Confirm there is an interim layout option (`YYYY_home_TBA.html`) that includes 'coming soon' information from `interim.html` and does not include the calendar. This is the layout to specify in `index.html` that will act as a placeholder until the site is fully updated with the new year's content. The new  layout (YYYY_home_TBA.html) file should include the following (substitute appropriate year):
    - ` {% include 2025_includes/intro.html %}`
    - `{% include 2025_includes/interim.html %}`
    - `{% include 2025_includes/sponsors.html %}`
    - `{% include 2025_includes/contact.html %}`
    - `{% include 2025_includes/footer.html %}`
    - `{% include 2025_includes/js.html %}`

Be sure to comment out portions of the year's `header-menu.html` in `_includes/` so that header links for speakers, workshops, and calendar are not on public page. (This should be un-commented out when site is ready to go live with actual content, replacing interim layout.)

_Note that these pages still exist and you can review these pages during [local development](https://github.com/uc-love-data-week/uc-love-data-week.github.io/wiki/How-to-check-the-website-locally) by adding the corresponding `YYYY/[thing]` after the URL. For instance, add `2025/calendar` to see the calendar page._

#### 5) In `_config.yml` in repository home directory, add current year `_YYYY_pages` to `include` for google site verification:

![image](https://github.com/uc-love-data-week/uc-love-data-week.github.io/assets/12926059/9bd41997-867f-4db0-80df-50a23626613c)

(Note: ignore `_2016_pages` in this list. That is the original `pages` folder that came with this website template, we just haven't gotten around to deleting it.)

#### 6) Finally, update `index.html` in the repo home directory to include the new year's layout. 

This will likely first be the interim (TBA) layout, as placeholder while workshop content is decided.

This will look something like:

<img width="275" height="234" alt="update_index" src="https://github.com/user-attachments/assets/d66dae0b-6a01-4b7e-b01a-d9b985cd0dfa" />
rl)

   