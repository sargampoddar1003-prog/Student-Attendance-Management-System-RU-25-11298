
import java.io.*;
import java.util.*;
 
class Student {
    private int rollNo;
    private String name;
    private int classesAttended;
    private int classesHeld;
 
    public Student(int rollNo, String name) {
        this(rollNo, name, 0, 0);
    }
 
    public Student(int rollNo, String name, int attended, int held) {
        this.rollNo = rollNo;
        this.name = name;
        this.classesAttended = attended;
        this.classesHeld = held;
    }
 
    public int getRollNo() { return rollNo; }
    public String getName() { return name; }
    public int getClassesAttended() { return classesAttended; }
    public int getClassesHeld() { return classesHeld; }
 
    public void markAttendance(char status) {
        classesHeld++;
        if (Character.toUpperCase(status) == 'P') {
            classesAttended++;
        }
    }
 
    public double getPercentage() {
        if (classesHeld == 0) return 0.0;
        return (classesAttended * 100.0) / classesHeld;
    }
 
    public String toFileRecord() {
        return rollNo + "|" + name.replace("|", " ") + "|" +
               classesAttended + "|" + classesHeld;
    }
 
    public String toString() {
        return rollNo + " | " + name + " | Attendance: " +
               classesAttended + "/" + classesHeld + " | " +
               String.format(Locale.US, "%.1f", getPercentage()) + "%";
    }
}
 
public class StudentAttendanceManagement {
    private static final String FILE_NAME = "students.txt";
    private static final double DEFAULT_THRESHOLD = 75.0;
    private final ArrayList<Student> students = new ArrayList<>();
 
    public StudentAttendanceManagement() {
        loadFromFile();
    }
 
    private Student findStudent(int rollNo) {
        for (Student student : students) {
            if (student.getRollNo() == rollNo) return student;
        }
        return null;
    }
 
    private void addStudent(Scanner sc) {
        System.out.print("Enter roll number: ");
        int roll = readInt(sc);
        if (findStudent(roll) != null) {
            System.out.println("Duplicate roll number not allowed.");
            return;
        }
 
        System.out.print("Enter student name: ");
        String name = sc.nextLine().trim();
        if (name.isEmpty()) {
            System.out.println("Name cannot be empty.");
            return;
        }
 
        students.add(new Student(roll, name));
        System.out.println("Student added. " + roll + " | " + name);
    }
 
    private void markAttendance(Scanner sc) {
        System.out.print("Enter roll number: ");
        int roll = readInt(sc);
        Student student = findStudent(roll);
 
        if (student == null) {
            System.out.println("Roll " + roll + " not found.");
            return;
        }
 
        System.out.print("Enter P for Present or A for Absent: ");
        String value = sc.nextLine().trim().toUpperCase(Locale.ROOT);
        if (!value.equals("P") && !value.equals("A")) {
            System.out.println("Invalid status. Enter only P or A.");
            return;
        }
 
        student.markAttendance(value.charAt(0));
        System.out.println("Attendance marked: " + student);
    }
 
    private void searchStudent(Scanner sc) {
        System.out.print("Enter roll number to search: ");
        int roll = readInt(sc);
        Student student = findStudent(roll);
        if (student == null) {
            System.out.println("Roll " + roll + " not found.");
        } else {
            System.out.println(student);
        }
    }
 
    private void showDefaulters() {
        System.out.println("Students below " + DEFAULT_THRESHOLD + "% attendance:");
        boolean found = false;
        for (Student student : students) {
            if (student.getPercentage() < DEFAULT_THRESHOLD) {
                System.out.println(student);
                found = true;
            }
        }
        if (!found) System.out.println("No defaulters found.");
    }
 
    private void sortByPercentage() {
        if (students.isEmpty()) {
            System.out.println("No students found.");
            return;
        }
 
        students.sort((a, b) -> {
            int result = Double.compare(b.getPercentage(), a.getPercentage());
            if (result == 0) return Integer.compare(a.getRollNo(), b.getRollNo());
            return result;
        });
 
        System.out.println("Students sorted by attendance (high to low):");
        for (int i = 0; i < students.size(); i++) {
            System.out.println((i + 1) + ". " + students.get(i));
        }
    }
 
    private void loadFromFile() {
        File file = new File(FILE_NAME);
        if (!file.exists()) return;
 
        try (BufferedReader reader = new BufferedReader(new FileReader(file))) {
            String line;
            while ((line = reader.readLine()) != null) {
                String[] parts = line.split("\\|", -1);
                if (parts.length != 4) continue;
 
                try {
                    int roll = Integer.parseInt(parts[0]);
                    String name = parts[1];
                    int attended = Integer.parseInt(parts[2]);
                    int held = Integer.parseInt(parts[3]);
 
                    if (findStudent(roll) == null && attended >= 0 &&
                        held >= 0 && attended <= held) {
                        students.add(new Student(roll, name, attended, held));
                    }
                } catch (NumberFormatException ignored) {
                    // Skip a damaged record and continue loading other records.
                }
            }
        } catch (IOException e) {
            System.out.println("Could not load saved data: " + e.getMessage());
        }
    }
 
    private void saveToFile() {
        try (BufferedWriter writer = new BufferedWriter(new FileWriter(FILE_NAME))) {
            for (Student student : students) {
                writer.write(student.toFileRecord());
                writer.newLine();
            }
            System.out.println("Data saved successfully in " + FILE_NAME);
        } catch (IOException e) {
            System.out.println("Error saving data: " + e.getMessage());
        }
    }
 
    private int readInt(Scanner sc) {
        while (true) {
            String input = sc.nextLine().trim();
            try {
                return Integer.parseInt(input);
            } catch (NumberFormatException e) {
                System.out.print("Please enter a valid whole number: ");
            }
        }
    }
 
    private void run() {
        Scanner sc = new Scanner(System.in);
        boolean running = true;
 
        while (running) {
            System.out.println("\n===== STUDENT ATTENDANCE MANAGEMENT =====");
            System.out.println("1. Add Student");
            System.out.println("2. Mark Attendance");
            System.out.println("3. Search Student");
            System.out.println("4. List Defaulters");
            System.out.println("5. Sort by Attendance (High to Low)");
            System.out.println("6. Display All Students");
            System.out.println("7. Exit");
            System.out.print("Enter your choice: ");
 
            int choice = readInt(sc);
            switch (choice) {
                case 1: addStudent(sc); break;
                case 2: markAttendance(sc); break;
                case 3: searchStudent(sc); break;
                case 4: showDefaulters(); break;
                case 5: sortByPercentage(); break;
                case 6:
                    if (students.isEmpty()) System.out.println("No students found.");
                    else for (Student s : students) System.out.println(s);
                    break;
                case 7:
                    saveToFile();
                    running = false;
                    System.out.println("Thank you. Program closed.");
                    break;
                default:
                    System.out.println("Invalid choice. Please select 1 to 7.");
            }
        }
        sc.close();
    }
 
    public static void main(String[] args) {
        new StudentAttendanceManagement().run();
    }
}
