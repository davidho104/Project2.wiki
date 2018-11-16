````-- user table`
`CREATE TABLE users (`
`user_id`
`first_name`
`last_name`
`email`
`phone`
`location`
`lat`
`long`
`picture`
`permission_id`
`department_id`
`);`

`-- permission table`
`--  type: admin, manager, employee`
`CREATE TABLE permission (`
`permission_id`
`type`
`);`

`-- department table`
`--  i.e. sales, dev, operation, hr`
`CREATE TABLE department (`
`department_id`
`department`
`);`


`-- question/answer table`
`-- type: multiple choices, true and false, fill in`
`-- note: the node.js program will automatically insert questions into the table based on user's answer of previous question`
`--          it then has next_question_id to lead to the next question.`
`CREATE TABLE quiz (`
`question_id`
`category_id`
`type_id`
`question`
`choices`
`answer`
`next_question_id`
`);`

`CREATE TABLE question_types (`
`type_id`
`type`
`);`

`-- category table`
`--  i.e. food, interest, book, HR, 401k`
`CREATE TABLE categories (`
`category_id`
`category`
`);`

`-- result table`
`CREATE TABLE results (`
`user_id`
`question_id`
`user_answer`
`score`
`order_of_questions`
`date_taken`
`);`



 ```