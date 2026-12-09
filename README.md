# SQL-SOLUTION
-- Create Database
CREATE DATABASE StudentDB;

USE StudentDB;

-- Create Student Table
CREATE TABLE Students (
    student_id INT PRIMARY KEY,
    name VARCHAR(50),
    department VARCHAR(50),
    age INT,
    marks INT
);

-- Insert Records
INSERT INTO Students VALUES
(1, 'Arun', 'ECE', 21, 85),
(2, 'Priya', 'CSE', 22, 90),
(3, 'Kumar', 'EEE', 21, 78);

-- Display All Records
SELECT * FROM Students;

-- Update Student Marks
UPDATE Students
SET marks = 95
WHERE student_id = 1;

-- Delete a Record
DELETE FROM Students
WHERE student_id = 3;

-- Display Students with Marks Above 80
SELECT * FROM Students
WHERE marks > 80;

-- Sort Students by Marks
SELECT * FROM Students
ORDER BY marks DESC;
