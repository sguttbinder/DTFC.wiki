This web app uses the following API routes to update the page to create tasks, projects, and users.

# Users

# Projects
* A logged in user may add, view, update, and delete projects.
  * POST api/projects – Creates a new project when submitting a project form.
  * GET api/projects/:project_id – Displays information and related tasks about a specific project.
  * PUT api/projects:project_id – Updates the name of an already created project.
  * DELETE api/projects/:/project_id – Deletes a project and all associated tasks.

# Tasks
  * POST api/projects/project_id/tasks/task_id – Creates a new task when submitting a task form.
  * GET api/projects/project_id/tasks/:task_id – Displays specific tasks in Project task view.
  * PUT api/projects/project_id/tasks/:task_id – Updates the name and/or description of an already created task.
  * DELETE api/projects/project_id/tasks/:task_id – Deletes a specific task
