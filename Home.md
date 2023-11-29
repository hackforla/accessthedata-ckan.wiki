[This wiki is under development. Information here may be moved to other pages or markdown files within the text.

# Key Technologies
- Client
  - HTML
  - CSS
  - [Bootstrap 5](https://getbootstrap.com/docs/5.0/getting-started/introduction/) (from CKAN)
- Backend (generating static HTML and API)
  - [Python 3.10](https://docs.python.org/3.10/)
    - [Django](https://www.djangoproject.com/)
    - [Jinja2](http://jinja.pocoo.org/) (HTML templating)
- CKAN
- [Docker](https://docs.docker.com)
- [Postgres](https://www.postgresql.org/)
- Amazon Web Services

# About CKAN
[CKAN](https://ckan.org/) is an open-source data-management system, and it is the heart of Access the Data. The core functionality of the site is handled by CKAN, and the current design is added as an extension.

The [CKAN documentation](https://docs.ckan.org/en/2.10/contents.html) is well-maintained and includes information at all levels of use, including [users](https://docs.ckan.org/en/2.10/user-guide.html#using-ckan), [admins](https://docs.ckan.org/en/2.10/sysadmin-guide.html), and [maintainers](https://docs.ckan.org/en/2.10/maintaining/index.html). At the moment, developers will mostly need to pay attention to the [extending guide](https://docs.ckan.org/en/2.10/extensions/index.html) and the [theming guide](https://docs.ckan.org/en/2.10/theming/index.html), which are closely related.

When extending the base CKAN application, it's sometimes necessary to refer to the original CKAN code. For example, to extend an HTML template, you'll need to know the name of the template and the names of blocks used in it. We are currently extending [CKAN 2.10.1, which is available on GitHub](https://github.com/ckan/ckan/tree/ckan-2.10.1).

# Local Development
The main [README](https://github.com/hackforla/accessthedata-ckan/blob/main/README.md) is from the [CKAN Docker](https://github.com/ckan/ckan-docker) project that this repo was based on. It may eventually be updated, but it includes good information for getting the app running locally in docker. See the section on [Development Mode](https://github.com/hackforla/accessthedata-ckan/blob/main/README.md#development-mode): 

To build the images:

	docker compose -f docker-compose.dev.yml build

To start the containers:

	docker compose -f docker-compose.dev.yml up


# Contributing code
The main branch of the repository is `main`. [ATD did not require a `development` branch during the MVP phase, but it will become necessary once a deployed instance of the project exists.]

When making changes to the code, create a branch off of `main` and create a pull request to merge the changes into `main`. [To come: Procedures for approving a PR.]

# Repo Organization
AtD is a CKAN extension, and all of the code modifying the app is located in [src/ckanext-hack4laatd/](https://github.com/hackforla/accessthedata-ckan/tree/main/src/ckanext-hack4laatd). Other directories (`ckan` and `postgres`) manage the deployment of the app. The `ckanext-hack4laatd` directory was set up using the CKAN extension tool, and most of the current development has been in the nested [hack4laatd](https://github.com/hackforla/accessthedata-ckan/tree/main/src/ckanext-hack4laatd/ckanext/hack4laatd) directory.

## hack4laatd
Within the main extension directory, the points of interest are:
- [assets/style.css](https://github.com/hackforla/accessthedata-ckan/blob/main/src/ckanext-hack4laatd/ckanext/hack4laatd/assets/style.css). During MVP, styles were added to this single file for speed.
- [templates](https://github.com/hackforla/accessthedata-ckan/tree/main/src/ckanext-hack4laatd/ckanext/hack4laatd/templates). Templates to override and extend the templates provided by CKAN. 

# CSS Styles
During MVP CSS styles were managed in a single file, which was quick to iterate. Future phases of development may want to adopt a preprocessor (see [Assets](https://docs.ckan.org/en/2.10/contributing/frontend/assets.html) in CKAN's docs). CKAN is bundled with Bootstrap 5, and templates attempt to maintain the same conventions in classes.

