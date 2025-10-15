Note: this workflow assumes you have followed the process for [creating and stage the new year's site](https://github.com/uc-love-data-week/uc-love-data-week.github.io/wiki/Create-and-stage-new-year). 

#### 1) Populate workshop content in the year's `_data` folder

The basic structure of content in `workshops.yml` looks like this:

<img width="468" height="396" alt="image" src="https://github.com/user-attachments/assets/63e14a03-14cc-4566-8e59-682ee2754443" />

The `title` field is the workshop title that will be displayed on the website.

The `name` field is the short name that will show up in the URL when clicking on that workshop's modal. Each `name` should be unique for that name's .yml file.

The `speaker-type` field will always be "Speaker".

For `speakers`, specify name and organization. The `org` field under `speakers` should match the org abbreviation as specified in `campuses.yml`

The`img` field should be the name of the associated workshop logo/image from `assets/img`. This does _not_ need the relative path, just the file name of the image. These are re-used across years for workshops on similar content (e.g., R, Python, mapping, Wikipedia).

The `thumbnail` field should be the same as the `img` field.

The `alt` field contains the alt text for the `img` specified. You can look back at prior years' content to reuse alt text for selected `img` assets.



    - the `type` field should match the type abbreviation options as specified in `workshop_type.yml`
    - The fields for `description`, `registration-page`, `recording`, and `slides` will default to some type of 'coming soon' text if fields are left blank. Exact text is specified in `calendar.html` in the `_includes` folder for that year.
    - Encapsulate text for `description` and `title` fields in "double-quotes" and use `&quot;` when an apostrophe or single-quote is needed.
    - If formatting is needed in the `description` and `title` fields, such as bullet points, use html coding.
* For [`campuses.yml`](https://github.com/uc-love-data-week/uc-love-data-week.github.io/blob/main/_data/yml_2024/campuses.yml), images as specified in the `image` field should correspond to the relative path to the associated image in `assets/img`. The `p-campus` field specifies whether the campus will show on the front page for participating campus.
* For [`contacts.yml`](https://github.com/uc-love-data-week/uc-love-data-week.github.io/blob/main/_data/yml_2024/contacts.yml), emails have `&lt;at&gt;` instead of `@`. This is fine.
* For [`workshop_type.yml`](https://github.com/uc-love-data-week/uc-love-data-week.github.io/blob/main/_data/yml_2024/workshop_type.yml), the `type_color` field is blank; that is fine.
