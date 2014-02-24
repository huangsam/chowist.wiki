Note: The [forking workflow](https://www.atlassian.com/git/workflows#!workflow-forking) is used for this project. Contributors should submit pull requests to address the requests shown below:

### Frontend

- Filter UI/UX
    - Should we use [forms](http://foundation.zurb.com/docs/components/forms.html) and [sub-nav](http://foundation.zurb.com/docs/components/subnav.html) as filters?
    - Should we do a [button](http://foundation.zurb.com/docs/components/buttons.html) that selects random places?
- General UI/UX
    - Using [icon fonts](http://zurb.com/playground/foundation-icon-fonts-3) instead of tweaking .svg files.
    - Is a [SPA](http://en.wikipedia.org/wiki/Single-page_application) like [AngularJS](http://angularjs.org/) needed?

### Backend

- Filter processing
    - [REST API](https://github.com/huangsam/ciscochef/wiki/REST-API) backend calls or controller callbacks?
    - How will map animations be triggered, if any?
- ORM mapper
    - Most `mongoid` tutorials just do [scaffolding](http://support.mongohq.com/tutorials/rails-4-mongoid-heroku.html)...are there any real-world applications of `mongoid` on GitHub?

### Open ended

- Covering Cisco North America
    - Should we just do California?
    - Which [locations](http://www.cisco.com/web/siteassets/contacts/offices/us.html) to cover?
- Users
    - Do we need users in the application? Identify pros and cons of adding users.
    - Should we have a voting system for places using Cisco emails?