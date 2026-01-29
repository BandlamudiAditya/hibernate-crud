package com.example.util;

import com.example.dao.StudentDAO;
import com.example.entity.Student;

public class MainApp {

    public static void main(String[] args) {

        StudentDAO dao = new StudentDAO();

        // CREATE
        Student s1 = new Student("Rama", "Hyderabad");
        dao.saveStudent(s1);
        System.out.println("Student saved with ID: " + s1.getId());

        // READ
        Student fetched = dao.getStudent(s1.getId());
        if (fetched != null) {
            System.out.println("Fetched Student: " + fetched.getName());
        }

        // UPDATE
        fetched.setCity("Vijayawada");
        dao.updateStudent(fetched);
        System.out.println("Student updated");

        // DELETE (optional)
        // dao.deleteStudent(fetched.getId());
    }
}
