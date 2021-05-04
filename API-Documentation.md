This web app uses the following API routes to update the page to create tasks, projects, and users.

# Users


# Projects
* A logged in user may add, view, update, and delete projects.
  * POST api/projects (create new project when submitting project form)
* * GET api/projects/:project_id (include Task, Comment tables in fetch to save in redux)

PUT api/projects/:project_id

DELETE api/projects/:project_id



#Tasks
* A logged in user may add, view, update, and delete tasks.