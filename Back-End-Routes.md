This web app uses the following API routes to update the page to create tasks, projects, and users.

# Users
A user can create an authenticated Login and also be able to edit information on it. 
 * GET - api/users/:userId – Loads information on a specific user
 * GET - api/users/ –  Loads information on all user
 * POST api/users/ - User creation
 * DELETE api/users/:userId - User deletion
 * PUT api/users/:userId - User information updates

# Projects
* A logged in user may add, view, update, and delete projects.
  * GET api/projects/:project_id – Displays information on project
  * GET api/projects/ – Displays information on all projects
  * POST api/projects – Creates a new project
  * PUT api/projects:project_id – Updates the name of an already created project.
  * DELETE api/projects/:project_id – Deletes a project and all associated tasks.

# Tasks
  * GET api/tasks – Get all tasks in system
  * GET api/tasks/:tasksId – Get specific task
  * POST api/projects/:project_id/tasks/ – Creates a new task 
  * GET api/projects/project_id/tasks/:task_id – Gets data for a specific task.
  * PUT api/projects/project_id/tasks/:task_id – Updates the name and/or description of task
  * DELETE api/projects/project_id/tasks/:task_id – Deletes a specific task