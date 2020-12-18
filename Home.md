Welcome to the ChatingProgram-Final-Term-Project- wiki!

first - Create Database
1. db id is root, pw is projectGroup6

2. CREATE DATABASE userinfo;

3. use userinfo;

4. CREATE TABLE information(
ID VARCHAR(20) PRIMARY KEY NOT NULL,
NickName VARCHAR(20) NOT NULL,
Name VARCHAR(20) NOT NULL,
Birth DATE NOT NULL,Email VARCHAR(30) NOT NULL,
PhoneNum VARCHAR(13),
StatusMessage VARCHAR(100),
ConnectionStatus VARCHAR(7) DEFAULT "offline",
LatestAccess datetime DEFAULT NOW(),
PW VARCHAR(100) NOT NULL
);