# CGPA-Calculator
#include <iostream>
using namespace std;

int main() {
    int n; // number of subjects
    cout << "Enter number of subjects: ";
    cin >> n;

    float credits[n], gradePoints[n];
    float totalCredits = 0, weightedSum = 0;

    for (int i = 0; i < n; i++) {
        cout << "Enter credits for subject " << i+1 << ": ";
        cin >> credits[i];
        cout << "Enter grade point for subject " << i+1 << " (out of 10): ";
        cin >> gradePoints[i];

        weightedSum += credits[i] * gradePoints[i];
        totalCredits += credits[i];
    }

    float cgpa = weightedSum / totalCredits;
    cout << "\nYour CGPA is: " << cgpa << endl;

    return 0;
}
