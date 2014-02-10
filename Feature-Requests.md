A lot of these requests are open-ended by nature. I listed some concerns and questions below each feature in the hopes of driving a collaborator to implement quality features! My sub-points are certainly not exhaustive - feel free to make concerns and questions for yourself.

We are using the [forking workflow](https://www.atlassian.com/git/workflows#!workflow-forking) for this GitHub project. Thus, contributors are expected to submit PRs (pull requests) of implemented features that I either approve or reject. Don't be discouraged if your PR is rejected!

> Success is not final, failure is not fatal: it is the courage to continue that counts.
> *Winston Churchill*

Shown below is a list of features that have not been fully implemented:

- Covering states within Cisco's North American theater (OPEN-ENDED)
    - How will they be covered?
    - Should we just do California?
    - Identify [locations](http://www.cisco.com/web/siteassets/contacts/offices/us.html) first?
- Filter processing (BACK-END)
    - Dealing with AJAX and/or backend calls?
    - Need to remove [REST API](https://github.com/huangsam/ciscochef/wiki/REST-API) endpoints?
    - Should the backend trigger map animations?
- Filter criteria (BACK-END)
    - Should we add `cuisine_type`?
    - Should we add `sub-locations` like Sunnyvale, Santa Clara, etc?
    - Any more criteria in mind?
- Filter UI/UX (FRONT-END)
    - Can we use [forms](http://foundation.zurb.com/docs/components/forms.html) as filters?
    - Should we use [sub-nav](http://foundation.zurb.com/docs/components/subnav.html) as filters?
    - Can we do a **Random** button? What should it [look like](http://foundation.zurb.com/docs/components/buttons.html)?
- General UI/UX
    - Using [icon fonts](http://zurb.com/playground/foundation-icon-fonts-3) instead of tweaking .svg files.
    - Is a [SPA](http://en.wikipedia.org/wiki/Single-page_application) like [AngularJS](http://angularjs.org/) needed?
    - Do we need to use [Bootstrap](http://getbootstrap.com/) instead?
- [Mongoid](http://mongoid.org/en/mongoid/) ORM mapper (BACK-END)
    - Necessary setup [here](http://support.mongohq.com/tutorials/rails-4-mongoid-heroku.html) and [there](http://gorails.com/blog/rails-4-0-with-mongodb-and-mongoid) - but where will the model classes go?
    - How does our current [data model](https://github.com/huangsam/ciscochef/wiki/Data-Model) fare?
    - What should our future data model eventually be?
    - Do we need users in the application? Identify pros and cons of adding users.
- Survey/entry link so peers enter in restaurant name and feedback (OPEN-ENDED)
    - Host inside the app? Maybe deploying a [Sinatra app](http://www.sinatrarb.com/) inside the Rails app..
    - Separate webpage? What should the content be?
    - Is a navigation bar needed? [To-bar](http://foundation.zurb.com/docs/components/topbar.html), [Side-nav](http://foundation.zurb.com/docs/components/sidenav.html) or something else?
    - Interact with [Google Forms](http://www.google.com/google-d-s/createforms.html)?
- Voting system for places using Cisco emails (OPEN-ENDED)
    - Do we need it at all?
    - What is the business value of a voting system?