# CGPA-calculator
In this project, I developed a GPA and CGPA calculation system using C++ and Object-Oriented Programming concepts
#include <iostream>
using namespace std;
class Student {
private:
    int numSemesters, numCourses;
    float credit;

    float totalCreditsAll = 0;
    float totalGradePointsAll = 0;

    // Convert grade to grade point
    float getGradePoint(string grade) {
        if (grade == "A+") {
            return 4.0;
        }
        else if (grade == "A") {
            return 4.0;
        }
        else if (grade == "A-") {
            return 3.7;
        }
        else if (grade == "B+") {
            return 3.3;
        }
        else if (grade == "B") {
            return 3.0;
        }
        else if (grade == "B-") {
            return 2.7;
        }
        else if (grade == "C+") {
            return 2.3;
        }
        else if (grade == "C") {
            return 2.0;
        }
        else if (grade == "C-") {
            return 1.7;
        }
        else if (grade == "D") {
            return 1.0;
        }
        else if (grade == "F") {
            return 0.0;
        }
        else {
            cout << "Invalid grade entered! Please enter a valid grade (A, B+, etc).\n";
            return -1; // in case of invalid error
        }
    }

public:
    // Constructor
    Student() {
        numSemesters = 0;
    }

    // Input Function
    void input() {
        cout << "Enter number of semesters: ";
        cin >> numSemesters;

        for (int s = 1; s <= numSemesters; s++) {
            float semesterCredits = 0;
            float semesterGradePoints = 0;

            cout << "\n--- Semester " << s << " ---\n";
            cout << "Enter number of courses: ";
            cin >> numCourses;

            for (int i = 1; i <= numCourses; i++) {
                string grade;
                cout << "\nCourse " << i << endl;
                cout << "Enter grade (A, B+): ";
                cin >> grade;
                cout << "Enter credit hours: ";
                cin >> credit;

                float gp = getGradePoint(grade);

                semesterCredits += credit;
                semesterGradePoints += (gp * credit);
            }

            float gpa = semesterGradePoints / semesterCredits;
            cout << "Semester " << s << " GPA: " << gpa << endl;

            totalCreditsAll += semesterCredits;
            totalGradePointsAll += semesterGradePoints;
        }
    }

    // Compute + Output
    void output() {
        float cgpa = totalGradePointsAll / totalCreditsAll;
        cout << "\nFinal CGPA: " << cgpa << endl;
    }
};

int main() {
    int choice;
    int studentCount = 1;

    do {
        cout << "\n===== Entering Data for Student " << studentCount << " =====\n";

        Student s;
        s.input();
        s.output();

        studentCount++;

        cout << "\nEnter 1 to continue\n";
        cout << "Enter 2 to exit\n";
        cin >> choice;

    } while (choice != 2);

    cout << "\nProgram ended.\n";

    return 0;
}
