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
  * When I'm on the `/projects/:id` or `/users/:id/projects` pages:
    * I can click "Edit" to make changes to projects I have created.
      * So that I can fix any previous errors I made.

### Deleting Projects

* As a logged in user, I want to be able to Delete my projects by clicking a Delete button associated with the project that appears:
  * When I'm on the `/projects/:id` or `/users/:id/projects` pages:
    * I can click "Delete" to delete a project I have created.
      * So I can remove it if plans do not follow through

## Project Backings

### Create Pledge

* When I'm logged in, I want to be able to back a project I'm interested in by creating a pledge.
    * When I'm on the `/project/:projectId/rewards/:reward_id` page:
        * I can select from a list of detailed pledge options and their rewards or set a custom pledge amount.
            * So I can support a new product or service that I think will be beneficial to me.

### View Pledges

* When I'm logged in, I want to easily view all the current pledges I have made.
    * When I'm on the `/user/:id/backings` page:
        * I can view a list of pledges that I've made.
            * So that I can check to see which pledges have been processed and pledges that are still waiting to be fulfilled.

### Update Pledges

* When I'm logged in, I want to be able to easily edit the amount of a pledge that has still not been processed.
    * When I'm on the `/project/:projectId/rewards/:rewardId/edit` page:
        * I can select a different pledge option for a project or change the amount of a custom pledge.
            * So that I have the freedom to increase or decrease my support for a project as I deem fit.

### Remove Pledges

* When I'm logged in, I want to be able to remove a pledge I've given that hasn't processed.
    * When I'm on the `/project/:projectId/rewards/:rewardId` page:
        * I can easily click a button that removes my pledge from a project.
            * So that I can drop my support for a project I lose confidence in or if I can no longer afford to give a pledge.

## Search Bar / Results Page

### Get all Projects search by ‘project_name’ or ‘owner_name’

* Response returns results page which includes projects with project_name, or owner_name

* Successful response returns project data which includes project_name, project_description, project_previewImg, project_owner, pledged_amount, pledged_percentage_goal, days_left_to_pledge, category, and project_location

### Get all Projects by filter:

* User can filter searches with dropdown by project_startdate, project_enddate, pledged_amount, pledged_backers

* Successful response returns project data which includes project_name, project_description, project_previewImg, project_owner, pledged_amount, pledged_percentage_goal, days_left_to_pledge, category, and project_location

# Rewards
## Create Rewards

* When logged in as an Authorized owner of a project I want to be able to create rewards for my backers.
  * When I’m on the `/projects/:projectId` page the owner has a link to create and submit a new reward.
    * I can easily click a button to add a reward for my project.
      * So that I can reward my backers

## Viewing Rewards

* As a logged in or logged out user who is not the Authorized owner of a project I want to be able to view all rewards for the project.
  * When I’m on the `/project/:projectId/rewards` page the user can view all rewards for the project.
    * I can easily click a button to view the individual rewards in detail.
      * So I can determine if I want to back the project

* As a logged in or logged out user who is not the Authorized owner of a project I want to be able to view a specific reward for the project.
  * When I’m on the `/project/:projectId/rewards/:rewardId` page I can view detailed rewards for the project.
    * So I can easily see what my potential rewards are.
      * So I can determine if I want to back the project