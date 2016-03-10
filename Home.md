1. What we learned in this chapter
----------------------------------

+ Ruby on Rails is a web development framework written in the Ruby programming language.
+ Installing Rails, generating an application, and editing the resulting files is easy using a pre-configured cloud environment.
+ Rails comes with a command-line command called rails that can generate new applications (rails new) and run local servers (rails server).
+ We added a controller action and modified the root route to create a “hello, world” application.
+ We protected against data loss while enabling collaboration by placing our application source code under version control with Git and pushing the resulting code to a private repository at Bitbucket.
+ We deployed our application to a production environment using Heroku.

2. What we learned in this chapter
----------------------------------

+ Scaffolding automatically creates code to model data and interact with it through the web.
+ Scaffolding is good for getting started quickly but is bad for understanding.
+ Rails uses the Model-View-Controller (MVC) pattern for structuring web applications.
+ As interpreted by Rails, the REST architecture includes a standard set of URLs and controller actions for interacting with data models.
+ Rails supports data validations to place constraints on the values of data model attributes.
+ Rails comes with built-in functions for defining associations between different data models.
+ We can interact with Rails applications at the command line using the Rails console.

3. What we learned in this chapter
-------------------------------------

+ For a third time, we went through the full procedure of creating a new Rails application from scratch, installing the necessary gems, pushing it up to a remote repository, and deploying it to production.
+ The rails script generates a new controller with rails generate controller ControllerName <optional action names>.
+ New routes are defined in the file config/routes.rb.
+ Rails views can contain static HTML or embedded Ruby (ERb).
+ Automated testing allows us to write test suites that drive the development of new features, allow for confident refactoring, and catch regressions.
+ Test-driven development uses a “Red, Green, Refactor” cycle.
+ Rails layouts allow the use of a common template for pages in our application, thereby eliminating duplication.

5. What we learned in this chapter
----------------------------------

+ Using HTML5, we can define a site layout with logo, header, footer, and main body content.
+ Rails partials are used to place markup in a separate file for convenience.
+ CSS allows us to style the site layout based on CSS classes and ids.
+ The Bootstrap framework makes it easy to make a nicely designed site quickly.
+ Sass and the asset pipeline allow us to eliminate duplication in our CSS while packaging up the results efficiently for  production.
+ Rails allows us to define custom routing rules, thereby providing named routes.
+ Integration tests effectively simulate a browser clicking from page to page.

6.What we learned in this chapter
---------------------------------

+ Migrations allow us to modify our application’s data model.
+ Active Record comes with a large number of methods for creating and manipulating data models.
+ Active Record validations allow us to place constraints on the data in our models.
+ Common validations include presence, length, and format.
+ Regular expressions are cryptic but powerful.
+ Defining a database index improves lookup efficiency while allowing enforcement of uniqueness at the database level.
+ We can add a secure password to a model using the built-in has_secure_password method.

7. What we learned in this chapter
----------------------------------

+ Rails displays useful debug information via the debug method.
+ Sass mixins allow a group of CSS rules to be bundled and reused in multiple places.
+ Rails comes with three standard environments: development, test, and production.
+ We can interact with users as a resource through a standard set of REST URLs.
+ Gravatars provide a convenient way of displaying images to represent users.
+ The form_for helper is used to make forms for interacting with Active Record objects.
+ Signup failure renders the new user page and displays error messages automatically determined by Active Record.
+ Rails provides the flash as a standard way to display temporary messages.
+ Signup success creates a user in the database and redirects to the user show page, and displays a welcome message.
+ We can use integration tests to verify form submission behavior and catch regressions.
+ We can configure our production application to use SSL for secure communications and Puma for high performance.

8. What we learned in this chapter
-------------------------------------

+ Rails can maintain state from one page to the next using both temporary and persistent cookies.
+ The login form is designed to create a new session to log a user in.
+ The flash.now method is used for flash messages on rendered pages.
+ Test-driven development is useful when debugging by reproducing the bug in a test.
+ Using the session method, we can securely place a user id on the browser to create a temporary session.
+ We can change features such as links on the layouts based on login status.
+ Integration tests can verify correct routes, database updates, and proper changes to the layout.
+ We associate to each user a remember token and a corresponding remember digest for use in persistent sessions.
+ Using the cookies method, we create a persistent session by placing a permanent remember token cookie on the browser.
+ Login status is determined by the presence of a current user based on the temporary session’s user id or the permanent session’s unique remember token.
+ The application signs users out by deleting the session’s user id and removing the permanent cookie from the browser.
+ The ternary operator is a compact way to write simple if-then statements.

9. What we learned in this chapter
----------------------------------

+ Users can be updated using an edit form, which sends a PATCH request to the update action.
+ Safe updating through the web is enforced using strong parameters.
+ Before filters give a standard way to run methods before particular controller actions.
+ We implement an authorization using before filters.
+ Authorization tests use both low-level commands to submit particular HTTP requests directly to controller actions and high-level integration tests.
+ Friendly forwarding redirects users where they wanted to go after logging in.
+ The users index page shows all users, one page at a time.
+ Rails uses the standard file db/seeds.rb to seed the database with sample data using rake db:seed.
+ Running render @users automatically calls the _user.html.erb partial on each user in the collection.
+ A boolean attribute admin on users automatically gives a user.admin? boolean method.
+ Admins can delete users through the web by clicking on delete links that issue DELETE requests to the Users controller destroy action.
+ We can create a large number of test users using embedded Ruby inside fixtures.

10. What we learned in this chapter
-------------------------------------
+ Like sessions, account activations can be modeled as a resource despite not being Active Record objects.
+ Rails can generate Active Mailer actions and views to send email.
+ Action Mailer supports both plain-text and HTML mail.
+ As with ordinary actions and views, instance variables defined in mailer actions are available in mailer views.
+ Like sessions and account activations, password resets can be modeled as a resource despite not being Active Record objects.
+ Account activations and password resets use a generated token to create a unique URL for activating users or resetting passwords, respectively.
+ Both mailer tests and integration tests are useful for verifying the behavior of the User mailer.
+ We can send email in production using SendGrid.

11. What we learned in this chapter
-----------------------------------
+ Microposts, like Users, are modeled as a resource backed by an Active Record model.
+ Rails supports multiple-key indices.
+ We can model a user having many microposts using the has_many and belongs_to methods in the User and Micropost models, respectively.
+ The has_many/belongs_to combination gives rise to methods that work through the association.
+ The code user.microposts.build(...) returns a new Micropost object automatically associated with the given user.
+ Rails supports default ordering via default_scope.
+ Scopes take anonymous functions as arguments.
+ The dependent: :destroy option causes objects to be destroyed at the same time as associated objects.
+ Pagination and object counts can both be performed through associations, leading to automatically efficient code.
+ Fixtures support the creation of associations.
+ It is possible to pass variables to Rails partials.
+ The where method can be used to perform Active Record selections.
+ We can enforce secure operations by always creating and destroying dependent objects through their association.
+ We can upload and resize images using CarrierWave.

12. What we learned in this chapter
-----------------------------------

+ Rails’ has_many :through allows the modeling of complicated data relationships.
+ The has_many method takes several optional arguments, including the object class name and the foreign key.
+ Using has_many and has_many :through with properly chosen class names and foreign keys, we can model both active (following) and passive (being followed) relationships.
+ Rails routing supports nested routes.
+ The where method is a flexible and powerful way to create database queries.
+ Rails supports issuing lower-level SQL queries if needed.
+ By putting together everything we’ve learned in this book, we’ve successfully implemented user following with a status feed of microposts from followed users.

