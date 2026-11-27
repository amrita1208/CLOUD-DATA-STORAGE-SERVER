# CLOUD-DATA-STORAGE-SERVER

### NAME: M.AMRITA
### REG NO: 212225040019

## Aim

To create and configure an Amazon Relational Database Service (Amazon RDS) instance as a cloud data storage server, configure the required security settings, connect it to a web application, and perform database operations using the application.

## Algorithm / Steps

1. Create a Security Group for the RDS database.
2. Add an inbound rule to allow MySQL (Port 3306) access from the Web Security Group.
3. Create a DB Subnet Group using two Availability Zones.
4. Launch an Amazon RDS MySQL database instance.
5. Configure the database with the required identifier, username, password, storage, and instance class.
6. Associate the database with the created Security Group and Subnet Group.
7. Wait until the database status becomes **Available**.
8. Copy the RDS endpoint.
9. Open the web application using the provided Web Server IP address.
10. Enter the RDS endpoint, database name, username, and password.
11. Connect the application to the database.
12. Verify the connection by adding, editing, and deleting records in the Address Book application.


## Program

### Security Group Configuration

* Security Group Name: **DB Security Group**
* Inbound Rule: **MySQL/Aurora (3306)**
* Source: **Web Security Group**

### DB Subnet Group

* Name: **DB-Subnet-Group**
* VPC: **Lab VPC**

### Amazon RDS Configuration

* Engine: **MySQL**
* Template: **Dev/Test**
* Availability: **Multi-AZ**
* DB Instance Identifier: **lab-db**
* Username: **main**
* Password: **lab-password**
* Instance Class: **db.t3.micro**
* Storage: **20 GB (General Purpose SSD)**

### Connect the Application

```text
Endpoint : <RDS Endpoint>
Database : lab
Username : main
Password : lab-password
```

After submitting the above details, perform Add, Edit, and Delete operations on the Address Book application.

## Output
<img width="1920" height="1080" alt="Screenshot 2026-11-27 104029" src="https://github.com/user-attachments/assets/b699c4bf-ebcc-4f41-8fd7-854d1deb6dd5" />
<img width="1920" height="1020" alt="Screenshot 2026-11-27 104245" src="https://github.com/user-attachments/assets/009e4f6f-70d2-4183-b29e-22cd2c401e2f" />
<img width="1920" height="1020" alt="Screenshot 2026-11-27 104606" src="https://github.com/user-attachments/assets/49c1e91d-4811-4eff-9ee6-ec1e39d8ac62" />
<img width="1920" height="1020" alt="Screenshot 2026-11-27 105812" src="https://github.com/user-attachments/assets/5a55ace8-5067-44eb-b70f-9bf6da0fa49f" />
<img width="1920" height="1020" alt="Screenshot 2026-11-27 110236" src="https://github.com/user-attachments/assets/9e41f6a8-efb2-4d34-a8a4-420622dbf0b8" />
<img width="1920" height="1020" alt="Screenshot 2026-11-27 110337" src="https://github.com/user-attachments/assets/8a8781a8-07bc-4134-92d7-7d5fe38e0916" />



## Result

Thus, an Amazon RDS database instance was successfully created and configured as a cloud data storage server. The database was securely connected to a web application, and data operations such as inserting, updating, and deleting records were successfully performed through the application.

