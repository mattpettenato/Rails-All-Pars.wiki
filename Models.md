Models I need for my App:

Courses - courses will have many reviews

Course:
* name:string
* image_url:string
* slug:string

Review:
* title:string
* description:string
* score:integer
* belongs_to:course