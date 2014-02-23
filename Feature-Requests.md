A lot of these requests are open-ended by nature. I listed some concerns and questions below each feature in the hopes of driving a collaborator to implement quality features! My sub-points are certainly not exhaustive - feel free to make concerns and questions for yourself.

We are using the [forking workflow](https://www.atlassian.com/git/workflows#!workflow-forking) for this GitHub project. Thus, contributors are expected to submit PRs (pull requests) of implemented features that I either approve or reject. Don't be discouraged if your PR is rejected!

> Success is not final, failure is not fatal: it is the courage to continue that counts.
> *Winston Churchill*

Shown below is a list of features that have not been fully implemented:

- Covering Cisco's North American theater (OPEN-ENDED)
    - Should we just do California?
    - Which [locations](http://www.cisco.com/web/siteassets/contacts/offices/us.html) to cover?
- Filter processing (BACK-END)
    - AJAX call to [REST API](https://github.com/huangsam/ciscochef/wiki/REST-API) endpoints or raw backend calls?
    - How will map animations be triggered, if any?
- Filter UI/UX (FRONT-END)
    - Can we use [forms](http://foundation.zurb.com/docs/components/forms.html) as filters?
    - Should we use [sub-nav](http://foundation.zurb.com/docs/components/subnav.html) as filters?
    - Can we do a **Random** button? What should it [look like](http://foundation.zurb.com/docs/components/buttons.html)?
- General UI/UX (FRONT-END)
    - Using [icon fonts](http://zurb.com/playground/foundation-icon-fonts-3) instead of tweaking .svg files.
    - Is a [SPA](http://en.wikipedia.org/wiki/Single-page_application) like [AngularJS](http://angularjs.org/) needed?
- [Mongoid](http://mongoid.org/en/mongoid/) ORM mapper (BACK-END)
    - Do we need it at all?
    - Necessary setup [here](http://support.mongohq.com/tutorials/rails-4-mongoid-heroku.html) and [there](http://gorails.com/blog/rails-4-0-with-mongodb-and-mongoid) - but where will the model classes go?
    - How does our current [data model](https://github.com/huangsam/ciscochef/wiki/Data-Model) fare?
    - What should our future data model eventually be?
- Users (OPEN-ENDED)
    - Do we need users in the application? Identify pros and cons of adding users.
    - Should we have a voting system for places using Cisco emails?