This web app uses the following API routes to update the page to create tasks, projects, and users.

# Users
A user can create an authenticated Login and also be able to edit information on it. 
  * POST api/users/ - User creation via signup form
  * DELETE api/users/:user_id - User deletion via edit profile page
  * PUT api/users/user_id - User profile changes via form on profile page

# Projects
* A logged in user may add, view, update, and delete projects.
  * POST api/projects – Creates a new project when submitting a project form.
  * GET api/projects/:project_id – Displays information and related tasks about a specific project.
  * PUT api/projects:project_id – Updates the name of an already created project.
  * DELETE api/projects/:project_id – Deletes a project and all associated tasks.

# Tasks
* A logged in user may add, view, update, and delete tasks.
  * POST api/projects/project_id/tasks/:task_id – Creates a new task when submitting a task form.
  * GET api/projects/project_id/tasks/:task_id – Displays specific tasks in Project task view.
  * PUT api/projects/project_id/tasks/:task_id – Updates the name and/or description of an already created task.
  * DELETE api/projects/project_id/tasks/:task_id – Deletes a specific task
