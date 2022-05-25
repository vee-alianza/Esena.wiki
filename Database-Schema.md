![image](https://user-images.githubusercontent.com/92604480/170380282-6059fb81-079b-4cbc-94e0-252acd62ec26.png)

### **`users`**
| column name | data type | details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| firstName    | varchar(4, 30)    | not null |
| lastName    | varchar(4, 30)    | not null |
| occupation    | varchar(4, 30)    | not null |
| bio    | text    | not null |
| email       | varchar (3, 256)     | unique, not null |
| hashedPassword    | varchar  | not null |


### **`projects`**
| column name | data type | details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| name    | varchar(4, 30)    | not null |
| description    | varchar(4, 30)    | not null |
| startDate    | varchar(4, 30)    | not null |
| endDate    | text    | not null |
| isArchived     | varchar (3, 256)     | unique, not null |
| isPublic    | varchar  | not null |
| statusId    | varchar  | not null |
| priorityId    | varchar  | not null |
| ownerId  | varchar  | not null |

### **`tasks`**
| column name | data type | details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| name    | varchar(4, 30)    | not null |
| description    | text    | not null |
| isCompleted    | boolean    | not null |
| createDate    | date    | not null |
| endDate     | date (3, 256)     | unique, not null |
| statusId    | int  | not null |
| priorityId    | int  | not null |
| assigneeId    | int  | not null |
| assignerId  | int  | not null |