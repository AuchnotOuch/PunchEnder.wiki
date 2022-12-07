## Projects

### Create Projects

* When I am logged in, I want to be able to Create new projects.
  * When I'm on the `/new-project` page:
    * I can fill out a form and submit a new project.
      * So I can share my ideas or products with the world.

### Viewing Projects

* Whether I am logged in or not, I want to be able to Read (view) a selection of all available projects.
  * When I'm on the `/projects` page:
    * I can view the ten most recently posted projects.
      * So that I can explore the products that other people have created.

* Whether I am logged in or not, I want to be able to view a specific project and its details, including comments and the funding goal.
  * When I'm on the `/projects/:id` page:
    * I can view the contents of the project, as well as the associated comments.
      * So that I can explore projects of interest and optionally back them.

### Updating Projects

* As a logged in user, I want to be able to Update my projects by clicking an Edit button associated with the project that appears:
  * When I'm on the `/Projects/:id` or `/users/:id/Projects` pages:
    * I can click "Edit" to make changes to projects I have created.
      * So that I can fix any previous errors I made.

### Deleting Projects

* As a logged in user, I want to be able to Delete my projects by clicking a Delete button associated with the project that appears:
  * When I'm on the `/projects/:id` or `/users/:id/projects` pages:
    * I can click "Delete" to delete a project I have created.
      * So I can remove it if plans do not follow through
