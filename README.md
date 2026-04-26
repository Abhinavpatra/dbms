-- experiment - 1 - Employee records operations practice
-- creation - 1
CREATE TABLE Employee (
    id NUMBER(5) PRIMARY KEY,
    name VARCHAR(15) NOT NULL,
    phno NUMBER(10),
    salary NUMBER(10) NOT NULL
);

-- insert - 1
INSERT ALL
INTO employee VALUES (1, 'sunny', 8521180256, 80000)
INTO employee VALUES (2, 'hunny', 8521280256, 80000)
INTO employee VALUES (3, 'bunny', 8521380256, 80000)
INTO employee VALUES (4, 'gunny', 8521480256, 80000)
INTO employee VALUES (5, 'funny', 8521580256, 80000)
SELECT * FROM dual;

-- q - 1 - 1 : Display all employee details
SELECT * FROM employee;

-- q - 1 - 2 : Display one particular employee
SELECT * FROM employee
WHERE id = 1;

-- q - 1 - 3 : Modify sunny phone number
UPDATE employee
SET phno = 7424085343
WHERE name = 'sunny';

-- q - 1 - 4 : Modify salaries in range
UPDATE employee
SET salary = 60000
WHERE salary BETWEEN 50000 AND 70000;

-- q - 1 - 5 : Delete employee with id 2
DELETE FROM employee
WHERE id = 2;

-- q - 1 - 6 : Count total employees
SELECT COUNT(*) FROM employee;

-- q - 1 - 7 : Add start_date and update
ALTER TABLE employee ADD start_date DATE;

UPDATE employee SET start_date = TO_DATE('2013-02-10','YYYY-MM-DD') WHERE id = 1;
UPDATE employee SET start_date = TO_DATE('2013-02-11','YYYY-MM-DD') WHERE id = 3;
UPDATE employee SET start_date = TO_DATE('2013-02-11','YYYY-MM-DD') WHERE id = 4;
UPDATE employee SET start_date = TO_DATE('2013-02-11','YYYY-MM-DD') WHERE id = 5;

-- q - 1 - 8 : Employees by salary ascending
SELECT * FROM employee
ORDER BY salary ASC;


-- experiment - 2 - Student faculty department analysis
-- creation - 2
CREATE TABLE faculty (
    f_id NUMBER(5) PRIMARY KEY,
    f_name VARCHAR(10),
    research VARCHAR(15)
);

CREATE TABLE department (
    d_no NUMBER(5) PRIMARY KEY,
    d_name VARCHAR(10),
    no_of_student NUMBER(5)
);

CREATE TABLE students (
    id NUMBER(5) PRIMARY KEY,
    name VARCHAR(10),
    sems NUMBER(5),
    enrolled_year NUMBER(5),
    credit NUMBER(5),
    dept_no NUMBER(5),
    facul_id NUMBER(5),
    FOREIGN KEY (dept_no) REFERENCES department(d_no),
    FOREIGN KEY (facul_id) REFERENCES faculty(f_id)
);

-- insert - 2
INSERT ALL
INTO faculty VALUES (1, 'ram', 'data mining')
INTO faculty VALUES (2, 'shyam', 'machine')
INTO faculty VALUES (3, 'mohan', 'digital design')
INTO faculty VALUES (4, 'sohan', 'algebra')
SELECT * FROM dual;

INSERT ALL
INTO department VALUES (1, 'CSE', 60)
INTO department VALUES (2, 'ECE', 30)
INTO department VALUES (3, 'ME', 30)
INTO department VALUES (4, 'CE', 30)
INTO department VALUES (5, 'EEE', 30)
SELECT * FROM dual;

INSERT ALL
INTO students VALUES (1, 'sunny', 6, 2010, 50, 1, 4)
INTO students VALUES (2, 'bunny', 5, 2011, 55, 2, 3)
INTO students VALUES (3, 'hunny', 4, 2012, 57, 3, 2)
INTO students VALUES (4, 'gunny', 6, 2013, 60, 4, 1)
INTO students VALUES (5, 'tunny', 2, 2014, 61, 5, 4)
SELECT * FROM dual;

-- q - 2 - 1 : Students linked to ram
SELECT students.* FROM students
JOIN faculty ON students.facul_id = faculty.f_id
WHERE faculty.f_name = 'ram';

-- q - 2 - 2 : CSE students enrolled 2010
SELECT students.* FROM students
JOIN department ON students.dept_no = department.d_no
WHERE department.d_name = 'CSE'
AND students.enrolled_year = 2010;

-- q - 2 - 3 : Enrolled 2012 credit above 50
SELECT * FROM students
WHERE enrolled_year = 2012
AND credit > 50;

-- q - 2 - 4 : Count students enrolled 2010
SELECT COUNT(*) FROM students
WHERE enrolled_year = 2010;

-- q - 2 - 5 : Enrolled 2010 with sohan
SELECT students.* FROM students
JOIN faculty ON students.facul_id = faculty.f_id
WHERE students.enrolled_year = 2010
AND faculty.f_name = 'sohan';

-- q - 2 - 6 : Enrolled 2014 with max credit
SELECT * FROM students
WHERE enrolled_year = 2014
AND credit = (SELECT MAX(credit) FROM students);


-- experiment - 3 - Customer car insurance handling
-- creation - 3
CREATE TABLE customer (
    c_id NUMBER(5) PRIMARY KEY,
    c_name VARCHAR(15)
);

CREATE TABLE car (
    ca_id NUMBER(5) PRIMARY KEY,
    brand VARCHAR(15),
    cost NUMBER(5),
    ins_amt NUMBER(5),
    cust_id NUMBER(5),
    FOREIGN KEY (cust_id) REFERENCES customer(c_id)
);

-- insert - 3
INSERT ALL
INTO customer VALUES (1, 'sunny')
INTO customer VALUES (2, 'bunny')
INTO customer VALUES (3, 'hunny')
INTO customer VALUES (4, 'funny')
SELECT * FROM dual;

INSERT ALL
INTO car VALUES (1, 'eon', 20000, 10000, 1)
INTO car VALUES (2, 'honda', 30000, 10300, 2)
INTO car VALUES (3, 'eon', 50000, 15000, 3)
INTO car VALUES (4, 'honda', 15000, 20000, 4)
INTO car VALUES (5, 'toyota', 90000, NULL, 1)
SELECT * FROM dual;

-- q - 3 - 1 : Cars with insurance above 10000
SELECT * FROM car
WHERE ins_amt > 10000;

-- q - 3 - 2 : Customers owning eon car
SELECT customer.* FROM customer
JOIN car ON customer.c_id = car.cust_id
WHERE car.brand = 'eon';

-- q - 3 - 3 : Cars with null insurance
SELECT * FROM car
WHERE ins_amt IS NULL;

-- q - 3 - 4 : Cars sorted by cost desc
SELECT * FROM car
ORDER BY cost DESC;

-- q - 3 - 5 : Honda cars with insurance
SELECT * FROM car
WHERE brand = 'honda'
AND ins_amt IS NOT NULL;


-- experiment - 4 - Employee company join operations
-- creation - 4
CREATE TABLE COMP
(
    C_ID NUMBER PRIMARY KEY,
    C_NAME VARCHAR(10),
    C_CITY VARCHAR(10)
);

CREATE TABLE EMP
(
    E_ID NUMBER PRIMARY KEY,
    E_NAME VARCHAR(10),
    SALARY NUMBER,
    E_CITY VARCHAR(10),
    CC_ID NUMBER,
    FOREIGN KEY (CC_ID) REFERENCES COMP(C_ID)
);

-- insert - 4
INSERT ALL
INTO COMP VALUES(1, 'HP', 'JAIPUR')
INTO COMP VALUES(2, 'DELL', 'AHMADABAD')
INTO COMP VALUES(3, 'INFOSYS', 'AHMADABAD')
INTO COMP VALUES(4, 'CISCO', 'BOMBAY')
INTO COMP VALUES(5, 'ORACLE', 'PUNE')
SELECT * FROM DUAL;

INSERT ALL
INTO EMP VALUES(1, 'RAM', 50000, 'BOMBAY', 2)
INTO EMP VALUES(2, 'ROHIT', 60000, 'JAIPUR', 1)
INTO EMP VALUES(3, 'SACHIN', 80000, 'PUNE', 3)
INTO EMP VALUES(4, 'GURU', 50000, 'PUNE', 3)
INTO EMP VALUES(5, 'AMIT', 90000, 'AHABAD', 2)
SELECT * FROM DUAL;

-- q - 4 - 1 : Employees working in HP
SELECT EMP.*
FROM EMP JOIN COMP
ON CC_ID = C_ID
WHERE C_NAME = 'HP';

-- q - 4 - 2 : Name salary city in DELL
SELECT E_NAME, SALARY, E_CITY
FROM EMP JOIN COMP
ON CC_ID = C_ID
WHERE C_NAME = 'DELL';

-- q - 4 - 3 : DELL employees salary above 50000
SELECT E_NAME, SALARY, E_CITY
FROM EMP JOIN COMP
ON CC_ID = C_ID
WHERE C_NAME = 'DELL' AND SALARY > 50000;

-- q - 4 - 4 : Employee city equals company city
SELECT *
FROM EMP JOIN COMP
ON CC_ID = C_ID
WHERE COMP.C_CITY = EMP.E_CITY;

-- q - 4 - 5 : Employees not in HP company
SELECT *
FROM EMP JOIN COMP
ON CC_ID = C_ID
WHERE C_NAME <> 'HP';

-- q - 4 - 6 : Salary above INFOSYS maximum
SELECT *
FROM EMP
WHERE SALARY > (
    SELECT MAX(SALARY)
    FROM EMP
    JOIN COMP ON CC_ID = C_ID
    WHERE C_NAME = 'INFOSYS'
);

-- q - 4 - 7 : Employees by id ascending
SELECT *
FROM EMP
ORDER BY E_ID ASC;

-- q - 4 - 8 : Employees by id descending
SELECT *
FROM EMP
ORDER BY E_ID DESC;

-- q - 4 - 9 : Sum for duplicate salaries
SELECT SUM(SALARY)
FROM EMP
WHERE SALARY IN (
    SELECT SALARY
    FROM EMP
    GROUP BY SALARY
    HAVING COUNT(1) > 1
);

-- q - 4 - 10 : Duplicate salary sum above 10000
SELECT SUM(SALARY)
FROM EMP
WHERE SALARY IN (
    SELECT SALARY
    FROM EMP
    GROUP BY SALARY
    HAVING COUNT(1) > 1
)
AND SALARY > 10000;

-- q - 4 - 11 : Update city for employee id 3
UPDATE EMP
SET E_CITY = 'HYDRABAD'
WHERE E_ID = 3;


-- experiment - 5 - Faculty course student reporting
-- creation - 5
CREATE TABLE FACULTY (
    FId INTEGER PRIMARY KEY,
    Name VARCHAR(20),
    SALARY INTEGER,
    DEPT VARCHAR(10),
    DEPENDENTS VARCHAR(20)
);

CREATE TABLE STUDENTS (
    SId INTEGER PRIMARY KEY,
    Name VARCHAR(20),
    DEPT VARCHAR(10),
    YEAR INTEGER,
    SEM INTEGER,
    GRADEPOINT FLOAT,
    Grade VARCHAR(2),
    CId INTEGER
);

CREATE TABLE COURSES (
    CId INTEGER PRIMARY KEY,
    Name VARCHAR(20),
    SEM INTEGER,
    YEAR INTEGER,
    FacultyId INTEGER
);

-- insert - 5
INSERT INTO FACULTY VALUES (21,'Divyani',55000,'ECE','ksal');
INSERT INTO FACULTY VALUES (22,'Divya',56000,'CSE','sal');
INSERT INTO FACULTY VALUES (23,'vyani',50000,'ECE','ksl');
INSERT INTO FACULTY VALUES (24,'Abhijeet',70000,'CE','ksa');
INSERT INTO FACULTY VALUES (25,'Abhi',77000,'CSE','lal');
INSERT INTO FACULTY VALUES (26,'Jeet',45000,'CSE','alal');
INSERT INTO FACULTY VALUES (27,'Rakesh',53000,'ECE','al');
INSERT INTO FACULTY VALUES (28,'Sonu',60000,'EE','abc');
INSERT INTO FACULTY VALUES (29,'Alpha',53000,'ECE','cde');
INSERT INTO FACULTY VALUES (30,'Anand',62500,'ME','def');

INSERT INTO STUDENTS VALUES (101,'Aman','CSE',2014,6,9.6,'A',201);
INSERT INTO STUDENTS VALUES (102,'Nitin','ME',2012,8,8.6,'B',204);
INSERT INTO STUDENTS VALUES (103,'Priya','CE',2015,6,7.8,'C',203);
INSERT INTO STUDENTS VALUES (104,'Akash','ECE',2014,6,9.4,'A',201);
INSERT INTO STUDENTS VALUES (105,'Rahul','CE',2015,7,9.2,'A',203);
INSERT INTO STUDENTS VALUES (106,'Beta','CSE',2014,6,8.6,'B',201);

INSERT INTO COURSES VALUES (201,'dbms',6,2014,22);
INSERT INTO COURSES VALUES (202,'xyz',7,2014,21);
INSERT INTO COURSES VALUES (203,'structural',6,2015,24);
INSERT INTO COURSES VALUES (204,'dbms',8,2012,30);

-- q - 5 - 1 : Highest paid faculty
SELECT * FROM FACULTY
WHERE SALARY = (SELECT MAX(SALARY) FROM FACULTY);

-- q - 5 - 2 : Salary above top ECE
SELECT * FROM FACULTY
WHERE SALARY > (
    SELECT MAX(SALARY) FROM FACULTY WHERE DEPT = 'ECE'
);

-- q - 5 - 3 : A grade students course 201
SELECT * FROM STUDENTS
WHERE CId = 201 AND Grade = 'A' AND SEM = 6 AND YEAR = 2014;

-- q - 5 - 4 : Divya courses sem6 year2014
SELECT * FROM FACULTY F
JOIN COURSES C ON F.FId = C.FacultyId
WHERE F.Name = 'Divya'
AND C.SEM = 6 AND C.YEAR = 2014;

-- q - 5 - 5 : Faculty names with dependents
SELECT Name, DEPENDENTS FROM FACULTY;

-- q - 5 - 6 : Faculty teaching course details
SELECT F.Name, F.DEPT, C.Name, C.SEM, C.YEAR
FROM FACULTY F
JOIN COURSES C ON F.FId = C.FacultyId;


-- experiment - 6 - Banking account transaction analytics
-- creation - 6
CREATE TABLE BRANCH (
    BID NUMBER PRIMARY KEY,
    FNAME VARCHAR(20),
    FCITY VARCHAR(20)
);

CREATE TABLE CUSTOMER (
    CUSID NUMBER PRIMARY KEY,
    CNAME VARCHAR(20),
    LOC VARCHAR(20)
);

CREATE TABLE ACCOUNT (
    ANO NUMBER PRIMARY KEY,
    SDATE DATE,
    BAL NUMBER,
    CUSID NUMBER,
    BID NUMBER,
    FOREIGN KEY (CUSID) REFERENCES CUSTOMER(CUSID),
    FOREIGN KEY (BID) REFERENCES BRANCH(BID)
);

CREATE TABLE TRANSACTIONS (
    ANO NUMBER,
    AMOUNT NUMBER,
    BID NUMBER,
    T_DATE DATE,
    FOREIGN KEY (ANO) REFERENCES ACCOUNT(ANO),
    FOREIGN KEY (BID) REFERENCES BRANCH(BID)
);

-- insert - 6
INSERT INTO BRANCH VALUES (1,'PAONA','IMPHAL');
INSERT INTO BRANCH VALUES (2,'THANGAL','IMPHAL');
INSERT INTO BRANCH VALUES (3,'CIRCLE','DELHI');
INSERT INTO BRANCH VALUES (4,'MANDI','MUMBAI');

INSERT INTO CUSTOMER VALUES (1,'LEONARD','NEW YORK');
INSERT INTO CUSTOMER VALUES (2,'RACHEL','KASHMIR');
INSERT INTO CUSTOMER VALUES (3,'ROSS','DELHI');
INSERT INTO CUSTOMER VALUES (4,'XYZ','MUMBAI');

INSERT INTO ACCOUNT VALUES (1,TO_DATE('2013-08-02','YYYY-MM-DD'),10000,2,3);
INSERT INTO ACCOUNT VALUES (2,TO_DATE('2014-01-10','YYYY-MM-DD'),20000,1,1);
INSERT INTO ACCOUNT VALUES (3,TO_DATE('2015-05-15','YYYY-MM-DD'),17000,3,2);
INSERT INTO ACCOUNT VALUES (4,TO_DATE('2016-07-20','YYYY-MM-DD'),16000,1,3);
INSERT INTO ACCOUNT VALUES (5,TO_DATE('2017-03-11','YYYY-MM-DD'),26000,4,4);

INSERT INTO TRANSACTIONS VALUES (2,15000,1,TO_DATE('2017-02-14','YYYY-MM-DD'));
INSERT INTO TRANSACTIONS VALUES (2,14000,1,TO_DATE('2017-02-14','YYYY-MM-DD'));
INSERT INTO TRANSACTIONS VALUES (3,16000,2,TO_DATE('2017-02-14','YYYY-MM-DD'));

-- q - 6 - 1 : Average balance over 10000
SELECT B.FNAME, AVG(A.BAL) AS AVG_BAL
FROM BRANCH B JOIN ACCOUNT A ON B.BID = A.BID
GROUP BY B.FNAME
HAVING AVG(A.BAL) > 10000;

-- q - 6 - 2 : Branch city starts i
SELECT * FROM BRANCH
WHERE FCITY LIKE 'i%';

-- q - 6 - 3 : Account count per branch
SELECT B.FNAME, COUNT(A.ANO)
FROM BRANCH B JOIN ACCOUNT A ON B.BID = A.BID
GROUP BY B.FNAME;

-- q - 6 - 4 : Total balance of XYZ
SELECT C.CNAME, SUM(A.BAL)
FROM CUSTOMER C JOIN ACCOUNT A ON C.CUSID = A.CUSID
WHERE C.CNAME = 'XYZ'
GROUP BY C.CNAME;

-- q - 6 - 5 : Balance between 10000 and 20000
SELECT A.ANO, C.CNAME, C.LOC, A.BAL
FROM ACCOUNT A JOIN CUSTOMER C ON A.CUSID = C.CUSID
WHERE A.BAL BETWEEN 10000 AND 20000;

-- q - 6 - 6 : Transactions on 14-FEB-2017
SELECT C.CUSID, C.CNAME, T.AMOUNT, T.T_DATE
FROM CUSTOMER C
JOIN ACCOUNT A ON C.CUSID = A.CUSID
JOIN TRANSACTIONS T ON A.ANO = T.ANO
WHERE T.T_DATE = TO_DATE('2017-02-14','YYYY-MM-DD');


-- experiment - 7 - Hostel menu student management
-- creation - 7
CREATE TABLE HOSTEL (
    HNO NUMBER PRIMARY KEY,
    HNAME VARCHAR2(10),
    TYPE VARCHAR2(1)
);

CREATE TABLE MENU (
    HNO NUMBER,
    DAY VARCHAR2(10),
    BREAKFAST VARCHAR2(10),
    LUNCH VARCHAR2(10),
    DINNER VARCHAR2(10),
    FOREIGN KEY (HNO) REFERENCES HOSTEL(HNO)
);

CREATE TABLE WARDEN (
    WNAME VARCHAR2(10),
    QUAL VARCHAR2(10),
    HNO NUMBER,
    FOREIGN KEY (HNO) REFERENCES HOSTEL(HNO)
);

CREATE TABLE STUDENT (
    SID NUMBER PRIMARY KEY,
    SNAME VARCHAR2(10),
    GEN VARCHAR2(1),
    YEAR DATE,
    HNO NUMBER,
    FOREIGN KEY (HNO) REFERENCES HOSTEL(HNO)
);

-- insert - 7
INSERT INTO HOSTEL VALUES (1,'boys1','M');
INSERT INTO HOSTEL VALUES (2,'girls1','F');
INSERT INTO HOSTEL VALUES (3,'boys2','M');

INSERT INTO MENU VALUES (1,'TUESDAY','chow','rasma','aaloo');
INSERT INTO MENU VALUES (1,'MONDAY','poori','poha','paneer');
INSERT INTO MENU VALUES (2,'TUESDAY','idli','rice','dal');

INSERT INTO WARDEN VALUES ('tiken','MTECH',1);
INSERT INTO WARDEN VALUES ('ram','MBA',2);

INSERT INTO STUDENT VALUES (1,'anurag','M',TO_DATE('2012-02-02','YYYY-MM-DD'),1);
INSERT INTO STUDENT VALUES (2,'rahul','M',TO_DATE('2013-03-05','YYYY-MM-DD'),1);
INSERT INTO STUDENT VALUES (3,'riya','F',TO_DATE('2014-07-07','YYYY-MM-DD'),2);

-- q - 7 - 1 : Count hostels by type
SELECT TYPE, COUNT(*) FROM HOSTEL
GROUP BY TYPE;

-- q - 7 - 2 : Boys1 Tuesday menu
SELECT M.DAY, M.BREAKFAST, M.LUNCH, M.DINNER
FROM MENU M JOIN HOSTEL H ON M.HNO = H.HNO
WHERE H.HNAME = 'boys1'
AND M.DAY = 'TUESDAY';

-- q - 7 - 3 : Wardens per hostel
SELECT H.HNAME, COUNT(W.WNAME)
FROM HOSTEL H LEFT JOIN WARDEN W ON H.HNO = W.HNO
GROUP BY H.HNAME;

-- q - 7 - 4 : Students in boys1
SELECT H.HNAME, COUNT(S.SID)
FROM HOSTEL H JOIN STUDENT S ON H.HNO = S.HNO
WHERE H.HNAME = 'boys1'
GROUP BY H.HNAME;

-- q - 7 - 5 : Update Tuesday breakfast noodles
UPDATE MENU
SET BREAKFAST = 'noodles'
WHERE HNO = 1 AND DAY = 'TUESDAY';

-- q - 7 - 6 : Hostels exceeding boys1 strength
SELECT H.HNAME
FROM HOSTEL H JOIN STUDENT S ON H.HNO = S.HNO
GROUP BY H.HNAME
HAVING COUNT(S.SID) >
(
    SELECT COUNT(*) FROM STUDENT S2
    JOIN HOSTEL H2 ON S2.HNO = H2.HNO
    WHERE H2.HNAME = 'boys1'
);


-- experiment - 8 - Hospital appointments and fees
-- creation - 8
CREATE TABLE PATIENT (
    PId NUMBER PRIMARY KEY,
    PName VARCHAR2(50),
    Age NUMBER,
    Gender VARCHAR2(10),
    Disease VARCHAR2(50)
);

CREATE TABLE DOCTOR (
    DId NUMBER PRIMARY KEY,
    DName VARCHAR2(50),
    Specialization VARCHAR2(50),
    Salary NUMBER
);

CREATE TABLE APPOINTMENT (
    AId NUMBER PRIMARY KEY,
    PId NUMBER,
    DId NUMBER,
    ADate DATE,
    Fees NUMBER,
    FOREIGN KEY (PId) REFERENCES PATIENT(PId),
    FOREIGN KEY (DId) REFERENCES DOCTOR(DId)
);

-- insert - 8
INSERT INTO PATIENT VALUES (1,'Rahul',25,'Male','Fever');
INSERT INTO PATIENT VALUES (2,'Anita',35,'Female','Diabetes');
INSERT INTO PATIENT VALUES (3,'Amit',40,'Male','Heart');
INSERT INTO PATIENT VALUES (4,'Sneha',28,'Female','Cold');

INSERT INTO DOCTOR VALUES (101,'Dr. Sharma','General',50000);
INSERT INTO DOCTOR VALUES (102,'Dr. Mehta','Cardiologist',80000);
INSERT INTO DOCTOR VALUES (103,'Dr. Rao','Diabetologist',70000);

INSERT INTO APPOINTMENT VALUES (1001,1,101,TO_DATE('2026-04-05','YYYY-MM-DD'),500);
INSERT INTO APPOINTMENT VALUES (1002,2,103,TO_DATE('2026-04-06','YYYY-MM-DD'),700);
INSERT INTO APPOINTMENT VALUES (1003,3,102,TO_DATE('2026-04-07','YYYY-MM-DD'),1000);
INSERT INTO APPOINTMENT VALUES (1004,4,101,TO_DATE('2026-04-08','YYYY-MM-DD'),400);

-- q - 8 - 1 : Retrieve all patient details
SELECT * FROM PATIENT;

-- q - 8 - 2 : Doctors salary above 60000
SELECT * FROM DOCTOR
WHERE SALARY > 60000;

-- q - 8 - 3 : Patient names with appointments
SELECT P.PName, A.ADate
FROM PATIENT P JOIN APPOINTMENT A
ON P.PId = A.PId;

-- q - 8 - 4 : Patient count per doctor
SELECT DId, COUNT(PId)
FROM APPOINTMENT
GROUP BY DId;

-- q - 8 - 5 : Patients treated by 101
SELECT P.PName
FROM PATIENT P JOIN APPOINTMENT A
ON P.PId = A.PId
WHERE A.DId = 101;

-- q - 8 - 6 : Total fees by doctor
SELECT DId, SUM(Fees)
FROM APPOINTMENT
GROUP BY DId;

-- q - 8 - 7 : Update patient disease
UPDATE PATIENT
SET Disease = 'Flu'
WHERE PId = 1;

-- q - 8 - 8 : Patients age above 30
SELECT * FROM PATIENT
WHERE Age > 30;


-- experiment - 9 - Library issue return tracking
-- creation - 9
CREATE TABLE Author (
    author_id INT PRIMARY KEY,
    name VARCHAR(50)
);

CREATE TABLE Book (
    book_id INT PRIMARY KEY,
    title VARCHAR(100),
    author_id INT,
    price DECIMAL(6,2),
    FOREIGN KEY (author_id) REFERENCES Author(author_id)
);

CREATE TABLE Member (
    member_id INT PRIMARY KEY,
    name VARCHAR(50),
    department VARCHAR(50)
);

CREATE TABLE Issue (
    issue_id INT PRIMARY KEY,
    member_id INT,
    book_id INT,
    issue_date DATE,
    return_date DATE,
    FOREIGN KEY (member_id) REFERENCES Member(member_id),
    FOREIGN KEY (book_id) REFERENCES Book(book_id)
);

-- insert - 9
INSERT INTO Author VALUES (1,'R.K. Narayan');
INSERT INTO Author VALUES (2,'Chetan Bhagat');
INSERT INTO Author VALUES (3,'Rabindranath Tagore');
INSERT INTO Author VALUES (4,'William Shakespeare');
INSERT INTO Author VALUES (5,'J.K. Rowling');

INSERT INTO Book VALUES (101,'Malgudi Days',1,250);
INSERT INTO Book VALUES (102,'Five Point Someone',2,300);
INSERT INTO Book VALUES (103,'Gitanjali',3,200);
INSERT INTO Book VALUES (104,'Hamlet',4,350);
INSERT INTO Book VALUES (105,'Harry Potter',5,500);

INSERT INTO Member VALUES (1,'Amit','CSE');
INSERT INTO Member VALUES (2,'Riya','ECE');
INSERT INTO Member VALUES (3,'Rahul','ME');
INSERT INTO Member VALUES (4,'Sneha','CSE');
INSERT INTO Member VALUES (5,'Karan','IT');

INSERT INTO Issue VALUES (1,1,101,TO_DATE('2026-01-10','YYYY-MM-DD'),NULL);
INSERT INTO Issue VALUES (2,2,102,TO_DATE('2026-01-11','YYYY-MM-DD'),TO_DATE('2026-01-15','YYYY-MM-DD'));
INSERT INTO Issue VALUES (3,3,103,TO_DATE('2026-01-12','YYYY-MM-DD'),NULL);
INSERT INTO Issue VALUES (4,1,104,TO_DATE('2026-01-13','YYYY-MM-DD'),TO_DATE('2026-01-20','YYYY-MM-DD'));
INSERT INTO Issue VALUES (5,4,105,TO_DATE('2026-01-14','YYYY-MM-DD'),NULL);

-- q - 9 - 1 : Books with author names
SELECT B.title, A.name
FROM Book B JOIN Author A
ON B.author_id = A.author_id;

-- q - 9 - 2 : Books issued to member 1
SELECT B.title
FROM Issue I JOIN Book B
ON I.book_id = B.book_id
WHERE I.member_id = 1;

-- q - 9 - 3 : Books not returned yet
SELECT B.title
FROM Issue I JOIN Book B
ON I.book_id = B.book_id
WHERE I.return_date IS NULL;

-- q - 9 - 4 : Count total books
SELECT COUNT(*) FROM Book;

-- q - 9 - 5 : Update return date by id
UPDATE Issue
SET return_date = TO_DATE('2026-02-01','YYYY-MM-DD')
WHERE issue_id = 1;

-- q - 9 - 6 : Delete member record id 5
DELETE FROM Member
WHERE member_id = 5;

-- q - 9 - 7 : Books priced above 250
SELECT * FROM Book
WHERE price > 250;

-- q - 9 - 8 : Members who borrowed books
SELECT DISTINCT M.name
FROM Member M JOIN Issue I
ON M.member_id = I.member_id;


-- experiment - 10 - Railway reservation and tickets
-- creation - 10
CREATE TABLE Station (
    Station_ID NUMBER PRIMARY KEY,
    Name VARCHAR2(50),
    City VARCHAR2(50)
);

CREATE TABLE Train (
    Train_ID NUMBER PRIMARY KEY,
    Train_Name VARCHAR2(50),
    Source_Station NUMBER,
    Destination_Station NUMBER,
    FOREIGN KEY (Source_Station) REFERENCES Station(Station_ID),
    FOREIGN KEY (Destination_Station) REFERENCES Station(Station_ID)
);

CREATE TABLE Passenger (
    Passenger_ID NUMBER PRIMARY KEY,
    Name VARCHAR2(50),
    Age NUMBER,
    Gender VARCHAR2(10)
);

CREATE TABLE Ticket (
    Ticket_ID NUMBER PRIMARY KEY,
    Train_ID NUMBER,
    Journey_Date DATE,
    Class VARCHAR2(20),
    Fare NUMBER,
    FOREIGN KEY (Train_ID) REFERENCES Train(Train_ID)
);

CREATE TABLE Reservation (
    Reservation_ID NUMBER PRIMARY KEY,
    Passenger_ID NUMBER,
    Ticket_ID NUMBER,
    Seat_No NUMBER,
    Status VARCHAR2(20),
    FOREIGN KEY (Passenger_ID) REFERENCES Passenger(Passenger_ID),
    FOREIGN KEY (Ticket_ID) REFERENCES Ticket(Ticket_ID)
);

-- insert - 10
INSERT INTO Station VALUES (1,'Guwahati','Guwahati');
INSERT INTO Station VALUES (2,'Kolkata','Kolkata');
INSERT INTO Station VALUES (3,'Delhi','Delhi');
INSERT INTO Station VALUES (4,'Mumbai','Mumbai');
INSERT INTO Station VALUES (5,'Chennai','Chennai');

INSERT INTO Train VALUES (101,'Brahmaputra Express',1,3);
INSERT INTO Train VALUES (102,'Rajdhani Express',2,3);
INSERT INTO Train VALUES (103,'Duronto Express',3,4);
INSERT INTO Train VALUES (104,'Shatabdi Express',2,5);
INSERT INTO Train VALUES (105,'Garib Rath',1,2);

INSERT INTO Passenger VALUES (1,'Rahul',25,'Male');
INSERT INTO Passenger VALUES (2,'Priya',22,'Female');
INSERT INTO Passenger VALUES (3,'Amit',30,'Male');
INSERT INTO Passenger VALUES (4,'Neha',27,'Female');
INSERT INTO Passenger VALUES (5,'Arjun',35,'Male');

INSERT INTO Ticket VALUES (201,101,TO_DATE('2026-04-25','YYYY-MM-DD'),'Sleeper',500);
INSERT INTO Ticket VALUES (202,102,TO_DATE('2026-04-26','YYYY-MM-DD'),'AC',1500);
INSERT INTO Ticket VALUES (203,103,TO_DATE('2026-04-27','YYYY-MM-DD'),'AC',1800);
INSERT INTO Ticket VALUES (204,104,TO_DATE('2026-04-28','YYYY-MM-DD'),'Sleeper',700);
INSERT INTO Ticket VALUES (205,105,TO_DATE('2026-04-29','YYYY-MM-DD'),'AC',1200);

INSERT INTO Reservation VALUES (301,1,201,10,'Confirmed');
INSERT INTO Reservation VALUES (302,2,202,15,'Waiting');
INSERT INTO Reservation VALUES (303,3,203,5,'Confirmed');
INSERT INTO Reservation VALUES (304,4,204,8,'Cancelled');
INSERT INTO Reservation VALUES (305,5,205,12,'Confirmed');

-- q - 10 - 1 : Train source and destination
SELECT T.Train_Name, S1.Name AS Source, S2.Name AS Destination
FROM Train T
JOIN Station S1 ON T.Source_Station = S1.Station_ID
JOIN Station S2 ON T.Destination_Station = S2.Station_ID;

-- q - 10 - 2 : Passengers with confirmed reservation
SELECT P.*
FROM Passenger P
JOIN Reservation R ON P.Passenger_ID = R.Passenger_ID
WHERE R.Status = 'Confirmed';

-- q - 10 - 3 : Ticket count per train
SELECT Train_ID, COUNT(*)
FROM Ticket
GROUP BY Train_ID;

-- q - 10 - 4 : Passengers traveling in AC
SELECT P.Name
FROM Passenger P
JOIN Reservation R ON P.Passenger_ID = R.Passenger_ID
JOIN Ticket T ON R.Ticket_ID = T.Ticket_ID
WHERE T.Class = 'AC';

-- q - 10 - 5 : Update waiting to confirmed
UPDATE Reservation
SET Status = 'Confirmed'
WHERE Status = 'Waiting';

-- q - 10 - 6 : Delete cancelled reservations
DELETE FROM Reservation
WHERE Status = 'Cancelled';

-- q - 10 - 7 : Maximum fare from tickets
SELECT MAX(Fare) AS Max_Fare
FROM Ticket;

-- q - 10 - 8 : Passenger with train and date
SELECT P.Name, T.Train_ID, T.Journey_Date
FROM Passenger P
JOIN Reservation R ON P.Passenger_ID = R.Passenger_ID
JOIN Ticket T ON R.Ticket_ID = T.Ticket_ID;

-- q - 10 - 9 : Trigger prevent duplicate seat
CREATE OR REPLACE TRIGGER prevent_duplicate_seat
BEFORE INSERT ON Reservation
FOR EACH ROW
DECLARE
    seat_count NUMBER;
BEGIN
    SELECT COUNT(*) INTO seat_count
    FROM Reservation
    WHERE Ticket_ID = :NEW.Ticket_ID
    AND Seat_No = :NEW.Seat_No;
    IF seat_count > 0 THEN
        RAISE_APPLICATION_ERROR(-20001, 'Seat already booked for this ticket');
    END IF;
END;
/
