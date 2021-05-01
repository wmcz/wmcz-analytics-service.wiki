All datasets are available at https://wmcz.toolforge.org/datasets/periodic, and most of them can be queried via [Turnillo](https://wmcz-stats-turnilo.wmcloud.org/).

# dashboard-data

Data about Wikimedia Czech Republic's courses, as contained in the [Outreach Dashboard](https://outreachdashboard.wmflabs.org/). This does not include data from the [education program extension](https://www.mediawiki.org/wiki/Extension:Education_Program) era yet.

Aggregated data about individual courses are gathered by generator (contained in this repo; see above for details). Data about individual edits are computed in internal Wikimedia Foundation's analytics cluster, and the code is available in [wmcz-analytics-wmf-cluster](https://github.com/wmcz/wmcz-analytics-wmf-cluster).

## Tables

Not all tables are available in both `daily` and `monthly` datasets.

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
    * `upload_usages_count`: number of file usages
    * `wikis`: JSON-encoded list of wikis the course was active on

### wmcz_outreach_dashboard_courses_users

Description: Users who participated in WMCZ's courses

Available columns: