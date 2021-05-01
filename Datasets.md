All datasets are available at https://wmcz.toolforge.org/datasets/periodic, and most of them can be queried via [WMCZ Turnillo](https://wmcz-stats-turnilo.wmcloud.org/).

# dashboard-data

Data about Wikimedia Czech Republic's courses, as contained in the [Outreach Dashboard](https://outreachdashboard.wmflabs.org/). This does not include data from the [education program extension](https://www.mediawiki.org/wiki/Extension:Education_Program) era yet.

Aggregated data about individual courses are gathered by generator (contained in this repo; see above for details). Data about individual edits are computed in internal Wikimedia Foundation's analytics cluster, and the code is available in [wmcz-analytics-wmf-cluster](https://github.com/wmcz/wmcz-analytics-wmf-cluster).

Availability: Most data is updated daily, `wmcz_outreach_dashboard_edits` is updated monthly.

Format: TSV files

## Tables

### wmcz_outreach_dashboard_courses

Description: All courses held by Wikimedia Czech Republic. This does not include courses held during the education program era.

Available columns:

* `campaign`: campaign this course belongs to (studenti, seniory, knihovny, workshopy)
* `course_slug`: course name
* `course_start`: ISO-formated start date (when the course started)
* `course_end`: ISO-formated end date (when the course ended)
* `student_count`: number of participants in the course
* `edit_count`: number of total edits made by course participants
* `upload_count`: number of uploaded files by course participants
* `uploads_in_use`: number of uploaded files that are in use
*  `upload_usages_count`: number of file usages
*  `wikis`: JSON-encoded list of wikis the course was active on

### wmcz_outreach_dashboard_courses_users

Description: Users who participated in WMCZ's courses

Available columns:

* `campaign`: campaign this course belongs to (studenti, seniory, knihovny, workshopy)
* `course_slug`: course name
* `course_start`: ISO-formated start date (when the course started)
* `user_role`: user role (is either `student` or `facilitator`)
* `user_name`: name of the user
* `user_tenure_bucket`: user tenure, as-of end of course (can be `Under 1 day`, `1 to 7 days`, `7 to 30 days`, `30 to 90 days`, `90 days to 1 year`, `1 to 3 years`, `3 to 10 years`, `Over 10 years` or `Undefined`)
*  `user_editcount_bucket`: user editcount bucket, as-of end of course (can be `1-4`, `5-99`, `100-999`, `1000-9999`, `10000+`)

### wmcz_outreach_dashboard_edits

Description: All edits made by WMCZ course participants *during* the course

Available columns:

* `wiki_db`: wiki where the edit happened (cswiki for cs.wikipedia.org, enwiki for en.wikipedia.org, etc.)
* `campaign`: campaign for the course
* `course_slug`: course name
* `course_start`: ISO-formated start date (when the course started)
* `course_end`: ISO-formated end date (when the course ended)
* `user_name`: username of the editor
* `user_role`: user role (is either `student` or `facilitator`)
* `page_id`: page ID for the page the user edited (different IDs can mean different pages on different wikis!)
* `creates_new_page`: boolean, does the edit create a page?
* `page_namespace`: description of the namespace the user edited ([upstream docs](https://www.mediawiki.org/wiki/Special:MyLanguage/Help:Namespaces) for standard namespaces)
* `page_namespais_content`: boolean, is it a content namespace?
* `revision_id`: revision ID
* `revision_parent_id`: parent ID of the revision; 0 for revisions with no parent
* `event_timestamp`: timestamp of the edit
* `revision_text_bytes_diff`: difference in bytes
* `user_tenure_bucket`: user tenure, as-of end of course (can be `Under 1 day`, `1 to 7 days`, `7 to 30 days`, `30 to 90 days`, `90 days to 1 year`, `1 to 3 years`, `3 to 10 years`, `Over 10 years` or `Undefined`)
*  `user_editcount_bucket`: user editcount bucket, as-of end of course (can be `1-4`, `5-99`, `100-999`, `1000-9999`, `10000+`)
* `event_user_groups`: user groups the user is now (in JSON-encoded array)

# web-posts

Data about web posts made by Wikimedia Czech Republic on its [website](https://www.wikimedia.cz) or [blog](https://blog.wikimedia.cz).

This dataset is available on daily basis.

Format: TSV files, [SQL dump](https://wmcz.toolforge.org/datasets/periodic/web-posts/monthly/wmcz_web_posts_p.sql.gz)

## Tables

### blogposts

Description: Blogposts at blog.wikimedia.cz

### news_web

Description: News published at www.wikimedia.cz

### news_tags

Description: Relationship table; tags assigned to news in `news_web`

### news_categories

Description: Relationship table; categories assigned to news in `news_web`