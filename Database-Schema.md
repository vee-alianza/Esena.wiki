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

`owned_projects = db.relationship("Project", back_populates="owner")`
`teams = db.relationship("Team", back_populates="members")`

# **`projects`**
| column name | data type | details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| name    | varchar(255)    | not null |
| description    | text    | not null |
| startDate    | date    | not null |
| endDate    | date    | not null |
| isArchived     | boolean     | unique, not null |
| isPublic    | boolean  | not null |
| statusId    | integer  | not null |
| priorityId    | integer  | not null |
| ownerId  | integer  | not null |

`priority = db.relationship("Priority", back_populates="projects")`
`owner = db.relationship("User", back_populates="owned_projects")`
`status = db.relationship("Status", back_populates="projects")`
`tasks = db.relationship("Task, back_populates="project", cascade="all, delete-orphan")`
`team = db.relationship("Team", back_populates="project", cascade="all, delete-orphan")`

### **`tasks`**
| column name | data type | details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| name    | varchar(255)    | not null |
| description    | text    | not null |
| isCompleted    | boolean    | not null |
| createDate    | date    | not null |
| endDate     | date (3, 256)     | unique, not null |
| statusId    | int  | not null |
| priorityId    | int  | not null |
| assigneeId    | int  | not null |
| assignerId  | int  | not null |

`status = db.relationship("Status", back_populates="tasks")`
`priority = db.relationship("Priority", back_populates="tasks")`
`assigner = db.relationship("User", foreign_keys=[assigner_id])`
`assignee = db.relationship("User", foreign_keys=[assignee_id])`
`project = db.relationship("Project", back_populates="tasks")`
`comments = db.relationship("Comment", back_populates="task", cascade="all, delete-orphan")`