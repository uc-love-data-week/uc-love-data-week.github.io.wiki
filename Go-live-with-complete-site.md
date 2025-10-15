Note: this workflow assumes you have followed the process for [creating and stage the new year's site](https://github.com/uc-love-data-week/uc-love-data-week.github.io/wiki/Create-and-stage-new-year). 

#### 1) Populate workshop content in the year's `_data` folder

The basic structure of content in `workshops.yml` is:


> - title: 
>   name: 
>   speaker-type: "Speaker"
>   speakers: [
>     {name: placeholder1, org: org1},
>     {name: placeholder2, org: org2}
>  ]
>   img: 
>   thumbnail: 
>   alt: 
>   day:
>   time: 
>   start:
>   duration: 
>   type: 
>   description: 
>   registration-page: 
>   recording: 
>   slides: 


* For [`workshops.yml`](https://github.com/uc-love-data-week/uc-love-data-week.github.io/blob/main/_data/yml_2024/workshops.yml)
    - the `img` field should be the name of the associated image from `assets/img`. This does _not_ need the relative path, just the file name of the image.
    - all `name` fields should be unique for that year's .yml file
    - the `org` field under `speakers` should match the org abbreviation as specified in `campuses.yml`
    - the `type` field should match the type abbreviation options as specified in `workshop_type.yml`
    - The fields for `description`, `registration-page`, `recording`, and `slides` will default to some type of 'coming soon' text if fields are left blank. Exact text is specified in `calendar.html` in the `_includes` folder for that year.
    - Encapsulate text for `description` and `title` fields in "double-quotes" and use `&quot;` when an apostrophe or single-quote is needed.
    - If formatting is needed in the `description` and `title` fields, such as bullet points, use html coding.
* For [`campuses.yml`](https://github.com/uc-love-data-week/uc-love-data-week.github.io/blob/main/_data/yml_2024/campuses.yml), images as specified in the `image` field should correspond to the relative path to the associated image in `assets/img`. The `p-campus` field specifies whether the campus will show on the front page for participating campus.
* For [`contacts.yml`](https://github.com/uc-love-data-week/uc-love-data-week.github.io/blob/main/_data/yml_2024/contacts.yml), emails have `&lt;at&gt;` instead of `@`. This is fine.
* For [`workshop_type.yml`](https://github.com/uc-love-data-week/uc-love-data-week.github.io/blob/main/_data/yml_2024/workshop_type.yml), the `type_color` field is blank; that is fine.
