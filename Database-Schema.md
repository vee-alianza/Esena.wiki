![image](https://user-images.githubusercontent.com/92604480/170380282-6059fb81-079b-4cbc-94e0-252acd62ec26.png)

### **`users`**
| column name | data type | details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| userName    | varchar(4, 30)    | unique, not null |
| email       | varchar (3, 256)     | unique, not null |
| hashedPassword    | varchar  | not null |
| createdAt    | timestamp  | not null |
| updatedAt    | timestamp  | not null |