--Students id--

CREATE TABLE students(
    student_id INT PRIMARY KEY AUTOINCRIMENT,
    name VARCHAR (100),
    class INT(12),
    roll_no INT,
    addmission_date DATE 
);

INSERT INTO students(name, class, roll_no, admission_date)
VALUES
('Aman Toppo', 10, 1, '2025-04-01'),
('Abhishek Toppo', 10, 2, '2025-04-01'),
('Shadan Khan', 10, 3, '2025-04-01'),
('Rohan Kumar', 10, 4, '2025-04-02'),
('Ruhan Ali', 10, 5, '2025-04-02'),
('Nitish Singh', 11, 6, '2025-04-03'),
('Harry Kumar', 11, 7, '2025-04-03'),
('Rohit Sharma', 11, 8, '2025-04-04'),
('Priya Verma', 11, 9, '2025-04-04'),
('Anjali Gupta', 11, 10, '2025-04-05'),
('Karan Mishra', 12, 11, '2025-04-05'),
('Neha Singh', 12, 12, '2025-04-06'),
('Pooja Kumari', 12, 13, '2025-04-06'),
('Vikas Yadav', 12, 14, '2025-04-07'),
('Arjun Kumar', 12, 15, '2025-04-07'),
('Rahul Raj', 10, 16, '2025-04-08'),
('Sneha Sharma', 10, 17, '2025-04-08'),
('Deepak Kumar', 10, 18, '2025-04-09'),
('Komal Gupta', 11, 19, '2025-04-09'),
('Aditi Verma', 11, 20, '2025-04-10'),
('Manish Singh', 12, 21, '2025-04-10'),
('Saurabh Kumar', 12, 22, '2025-04-11'),
('Ritika Sharma', 12, 23, '2025-04-11'),
('Mohit Raj', 10, 24, '2025-04-12'),
('Nisha Kumari', 11, 25, '2025-04-12');


SELECT * FROM students;

