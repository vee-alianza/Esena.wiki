![image](https://user-images.githubusercontent.com/92604480/170380282-6059fb81-079b-4cbc-94e0-252acd62ec26.png)

# **`users`**
| column name | data type | details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| firstName    | varchar(40)    | not null |
| lastName    | varchar(40)    | not null |
| occupation    | varchar(150)    | not null |
| bio    | text    | not null |
| email       | varchar (255)     | unique, not null |
| hashedPassword    | varchar(255)  | not null |

`owned_projects = db.relationship("Project", back_populates="owner")` <br/>
`teams = db.relationship("Team", back_populates="members")`

# **`projects`**
| column name | data type | details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| name    | varchar(255)    | not null |
| description    | text    | not null |
| startDate    | date    | not null |
| endDate    | date    | not null |
| isArchived     | boolean     | not null |
| isPublic    | boolean  | not null |
| statusId    | integer  | not null |
| priorityId    | integer  | not null |
| ownerId  | integer  | not null |

`priority = db.relationship("Priority", back_populates="projects")` <br/>
`owner = db.relationship("User", back_populates="owned_projects")` <br/>
`status = db.relationship("Status", back_populates="projects")` <br/>
`tasks = db.relationship("Task, back_populates="project", cascade="all, delete-orphan")` <br/>
`team = db.relationship("Team", back_populates="project", cascade="all, delete-orphan")` <br/>

# **`tasks`**
| column name | data type | details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| name    | varchar(255)    | not null |
| description    | text    | not null |
| isCompleted    | boolean    | not null |
| createDate    | date    | not null |
| endDate     | date     | not null |
| statusId    | integer  | not null |
| priorityId    | integer | not null |
| assigneeId    | integer  | not null |
| assignerId  | integer  | not null |

`status = db.relationship("Status", back_populates="tasks")` <br/>
`priority = db.relationship("Priority", back_populates="tasks")` <br/>
`assigner = db.relationship("User", foreign_keys=[assigner_id])` <br/>
`assignee = db.relationship("User", foreign_keys=[assignee_id])` <br/>
`project = db.relationship("Project", back_populates="tasks")` <br/>
`comments = db.relationship("Comment", back_populates="task", cascade="all, delete-orphan")` <br/>

# **`teams`**
| column name | data type | details |
| ----------- | --------- | ------- |
| id   | integer   | pk, not null |
| project_id   | integer   | not null |
| member_id    | integer  | not null |

`project = db.relationship("Project", back_populates="team")` <br/>
`members = db.relationship("User", back_populates = "teams")` <br/>

# **`priorities`**
| column name | data type | details |
| ----------- | --------- | ------- |
| id   | integer   | pk, not null |
| name   | varchar(20)  | unique, not null |

`projects = db.relationship("Project", back_populates="priority")` <br/>
`tasks = db.relationship("Task", back_populates="priority")` <br/>

# **`statuses`**
| column name | data type | details |
| ----------- | --------- | ------- |
| id   | integer   | pk, not null |
| name   | varchar(20)  | unique, not null |

`tasks = db.relationship("Task", back_populates="status")` <br/>
`projects = db.relationship("Project", back_populates="status")` <br/>

# **`comments`**
| column name | data type | details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| content    | integer    | not null |
| create_date    | date    | not null |
| task_id   | integer    | not null |
| author_id   | integer    | not null |

`task = db.relationship("Task", back_populates="comments")` <br/>
`author = db.relationship("User")` <br/>