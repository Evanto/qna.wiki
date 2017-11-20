### 1. List table column names
ActiveRecord: List columns in table from console:    
`Model.column_names`   
`=> ["id", "user_id", "body", "commntable_type", "commentable_id", "created_at", "updated_at"]`
### 2. Create an objects with all params
`comment = Comment.create(id: 3, user_id: 3, body: "wg3", commntable_type: "Question", commentable_id: 25)` 
### 3. Check the number of records in a table  
`Model.count`   
`=> 3`   
### 4. Delete all records from a table 
`Model.destroy_all`  
if after this you check the number of records in this table with `Model.count`, the result will be `0`.
### 2 Switch to your db console
`rails db`   
this will bring you to the console of your project db (if you work in PG, it will be a pg console, if SQlite - sqlite console, etc.
### 2
### 2
### 2
### 2
### 2


