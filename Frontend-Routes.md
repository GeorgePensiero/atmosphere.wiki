# frontend routes

Component Structure
* Root
    * app
        * (components)
        

Routes defined in app

* /
    * home page 

* /login
    * SessionForm (backend route POST /api/session)

* /signup
    * LoginForm (backend route POST /api/users)

* /users/:user_id
    * UserShowPage (backend route GET /api/users)
        
* /story/:story_id
    *storyShowPage (backend route GET /api/stories/:id)
* /story/new
    * storyForm (POST /api/stories)
        * newStoryContainer
* /story/edit
    * storyForm (PATCH /api/stories/:id)
        * editStoryContainer

* /story/addComment 
    * CommentForm (POST /api/stories/:story_id/comments)
* /story/editComment
    * CommentForm (PATCH /api/stories/:story_id/comments/:id)