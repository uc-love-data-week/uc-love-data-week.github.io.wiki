Note: this workflow assumes you have followed the process for [creating and stage the new year's site](https://github.com/uc-love-data-week/uc-love-data-week.github.io/wiki/Create-and-stage-new-year). 

#### 1) Populate workshop content in the year's `_data` folder

The basic structure of content in `workshops.yml` looks like this:

<img width="464" height="411" alt="image" src="https://github.com/user-attachments/assets/1a04edb2-9ae3-49af-8793-6a3b861799cf" />

* The `title` field is the workshop title that will be displayed on the website.

* The `name` field is the short name that will show up in the URL when clicking on that workshop's modal. Each `name` should be unique for that name's .yml file.

* The `speaker-type` field will always be "Speaker".

* For `speakers`, specify name and organization. The `org` field under `speakers` should match the org abbreviation as specified in `campuses.yml`

* The`img` field should be the name of the associated workshop logo/image from `assets/img`. This does _not_ need the relative path, just the file name of the image. These are re-used across years for workshops on similar content (e.g., R, Python, mapping, Wikipedia).

* The `thumbnail` field should be the same as the `img` field.

* The `alt` field contains the alt text for the `img` specified. You can look back at prior years' content to reuse alt text for selected `img` assets.

* The `day` field specifies day of week of workshop, was specified in that year's `dates.yml`.

* The `time` field displays the plain text time information that will show on the modal. For instance `10:00am-10:50am` or `1:00pm-2:00pm`.

* The `start` field indicates start time of workshop. Note that this is _not_ using a 24 hour clock approach. A workshop that starts had 2:00pm would have `2` in the `start field`. 

* The `duration` field indicates length of workshop in minutes.

* The `type` field should match the type abbreviation options as specified in `workshop_type.yml`.

* The `description` field contains the workshop description. This field will default to some type of 'coming soon' text if fields are left blank. Exact text is specified in `calendar.html` in the `_includes` folder for that year.

* The `registration-page`, `recording`, and `slides` fields are for the URLs of the corresponding items.  These fields will default to some type of 'coming soon' text if fields are left blank. Exact text is specified in `calendar.html` in the `_includes` folder for that year.

Helpful formatting notes:
* Encapsulate text for `description` and `title` fields in "double-quotes" and use `&quot;` when an apostrophe or single-quote is needed.
* If formatting is needed in the `description` and `title` fields, such as bullet points, use html coding.

An example of what this looks like filled out:

<img width="1019" height="462" alt="image" src="https://github.com/user-attachments/assets/a75afe4c-a300-44ee-8867-a4150f2e44be" />

#### 2) Populate logistical content

This does not vary much year-to-year. Misc notes:

For [`campuses.yml`](https://github.com/uc-love-data-week/uc-love-data-week.github.io/blob/main/_data/yml_2024/campuses.yml), images as specified in the `image` field should correspond to the relative path to the associated image in `assets/img`. The `p-campus` field specifies whether the campus will show on the front page for participating campus.

For [`contacts.yml`](https://github.com/uc-love-data-week/uc-love-data-week.github.io/blob/main/_data/yml_2024/contacts.yml), emails have `&lt;at&gt;` instead of `@`. This is fine.

For [`workshop_type.yml`](https://github.com/uc-love-data-week/uc-love-data-week.github.io/blob/main/_data/yml_2024/workshop_type.yml), the `type_color` field is blank; that is fine.

#### 3) Format "live" layout

The .html files in `_YYYY_pages` all use the default layout `YYYY_default` so that there is no need to update layout in these files during switch from interim site to "live" site. Example [2025 default layout](https://github.com/uc-love-data-week/uc-love-data-week.github.io/blob/main/_layouts/2025_default.html) ensures consistent header and footer framework for all pages other than home landing page (e.g., calendar page, agenda page, speakers page, etc.).

As detailed in the prior step of creating and staging new year's content, the site uses an [interim layout named `YYYY_home_TBA.html`](https://github.com/uc-love-data-week/uc-love-data-week.github.io/wiki/Create-and-stage-new-year#4-set-up-interim-layout).

The "live" layout - the layout used for when the site is "live" with modal workshop buttons on home page, as well as speaker, calendar, and agenda pages available from header-menu - is specified in `YYYY_home.html`. Example [2025 home layout](https://github.com/uc-love-data-week/uc-love-data-week.github.io/blob/main/_layouts/2025_home.html) is very similar to the default layout, and the TBA layout, but it removes the interim section and adds back in the workshop details.

**NOTE**: You will need to un-comment out portions of the year's `header-menu.html` in `_includes/` so that header links for speakers, workshops, and calendar are on the landing page home header menu. Also confirm that relevant portions in `intro.html` are un-commented out. ([Example commit changes](https://github.com/uc-love-data-week/uc-love-data-week.github.io/commit/eb9ff5a109db83aaf25ecab4b4fcc8203732f2d3).)




#### 4) Update `index.html` to full site

When there is sufficient content in `workshops.yml` to start advertising UC Love Data Week registrations, update the layout in `index.html` (which is in the main website directory) from the "interim" (`YYYY_home_TBA`) layout to the live (`YYYY_home`) layout.

<img width="310" height="209" alt="image" src="https://github.com/user-attachments/assets/52152126-9465-4b9d-bef2-2aee86374bf5" />
