### E-R Diagram
![image](https://user-images.githubusercontent.com/24909656/97380403-4dc42680-190a-11eb-98cd-9f16234a3a3f.png)

### Schema
![image](https://user-images.githubusercontent.com/24909656/97381091-b364e280-190b-11eb-8581-c195afaa23f9.png)

```
Table User {
  _id int [pk, increment]
  nickname varchar(20)
  email varchar(50)
  password varchar(255)
  github_id varchar(50)
}

Table Issue {
  _id int [pk, increment]
  is_open tinyint(1)
  title varchar(100)
  author_id int [ref: - User._id]
  milestone_id int [ref: - Milestone._id]
  created_at datetime
  updated_at datetime
}

Table Label {
  _id int [pk, increment]
  name varchar(50)
  description varchar(100)
  color varchar(10)
}

Table Milestone {
  _id int [pk, increment]
  is_open tinyint(1)
  title varchar(100)
  description text
  due_date date
  deleted_at datetime
}

Table Comment {
  _id int [pk, increment]
  mandatory tinyint(1)
  issue_id int [ref: - Issue._id]
  user_id int [ref: - User._id]
  detail text
  created_at datetime
  updated_at datetime
}

Table IssueAssignee {
  issue_id int [ref: < Issue._id]
  user_id int [ref: < User._id]
}

Table IssueLabel {
  issue_id int [ref: < Issue._id]
  label_Id int [ref: < Label._id]
}
```