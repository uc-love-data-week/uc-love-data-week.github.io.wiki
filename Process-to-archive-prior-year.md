Before a new year's website is created, the prior year's website is archived. Sites for previous years are accessible via a drop down list from the main page header:

![image](https://github.com/uc-love-data-week/uc-love-data-week.github.io/assets/12926059/6386b73e-2bf2-4b65-af29-bb9928e5ebc0)

Previous years are also retrievable by adding `/YYYY` after the main base URL. For example `https://uc-love-data-week.github.io/2023/`.

_**NOTE**: Starting with 2025, all .html permlinks included the year from the start. This makes the archiving process much simpler: the only step that should be needed is adding the archived year to the dropdown menu for 'previous years' (part of Step 2 below). However, the steps below are maintained here since they remain useful to double check during the annual archiving process. Step 3 is useful to re-run during archiving, in case additional content has been added._

Archiving process:

#### 1) Update permalinks for all `.html` files in `_YYYY_pages` folder to include archive site year.  

For current live site, permalinks are named to correspond to named page on website, such as `https://uc-love-data-week.github.io/agenda`. For archiving, permalinks include the associated year in `/YYYY/` prior to the named page, such as `https://uc-love-data-week.github.io/2023/agenda`.

Edit .html file headers permalink to be:  permalink: /YYYY/agenda


![image](https://github.com/uc-love-data-week/uc-love-data-week.github.io/assets/12926059/0db30acb-7e35-48d3-af03-eebe009f51f3)

#### 2) Update header menu to reflect year

Similar to above, live site header menu is default named to not include year. Header menu on archived site needs to include year, to keep year's site self-contained, rather than redirect back to live/current year site. 

In `header-menu.html` in that year's `_includes/YYYY_includes` folder, update all header options - workshops, calendar, contacts, etc. - to include year.

![image](https://github.com/uc-love-data-week/uc-love-data-week.github.io/assets/12926059/41b2fb83-ee29-4eca-8d05-dc670216bc43)

Be sure to also add the year to the dropdown menu for 'previous years'.

![image](https://github.com/uc-love-data-week/uc-love-data-week.github.io/assets/12926059/ece1ec60-5bda-4f7d-b021-9acdd5ae03b5)

Also need to update `workshops_info.html` in `includes` to reflect year:

![image](https://github.com/uc-love-data-week/uc-love-data-week.github.io/assets/12926059/7e826f04-bf74-449e-b3f9-3bf46a36eecc)

#### 3) If not already done previously, run `_utilities/feedbuilder.py` to update content in `feeds` to include that year's workshops in search results.

See [scripts readme file (FEEDME.md)](https://github.com/uc-love-data-week/uc-love-data-week.github.io/blob/main/_utilities/FEEDME.md) for full details.



