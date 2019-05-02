### Staging-Management-System Database
The SMS Database consists of three schemas for each of the individual main services that contain our business logic. Each of the schemas is interconnected within their own service and do not have any contact with any other schema inside it. 

## Survey Service Schema
The survey service schema consists of eight tables, **responses**, **editors**, **survey history**, **junction_survey_questions**, **answers**, **surveys**, **questions**, and **question type.**

# Responses
The Id acts as the primary key for the table and answers_id acts as a foreign key to the answers table.
# Editors
The primary key is survey_id and survey