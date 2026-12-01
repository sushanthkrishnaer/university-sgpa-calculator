
# UNIVERSITY SGPA, CGPA & BACKLOG ANALYSER


d = {
    'A': 15,
    'B': 13,
    'C': 10,
    'D': 7,
    'E': 3,
    'F': 0
}

semester_results = []
backlog_details = []

total_credits = 0
total_grade_points = 0

# Number of semesters
n = int(input("Enter number of semesters: "))

# Semester loop
for sem in range(1, n + 1):

    print("\n========== SEMESTER", sem, "==========")

    subjects = int(input("Enter number of subjects: "))

    sem_credits = 0
    sem_grade_points = 0

    # Subject loop
    for i in range(1, subjects + 1):

        print("\nSubject", i)

        subject_name = input("Enter subject name: ").strip()
        credits = int(input("Enter subject credits: "))
        grade = input("Enter grade: ").strip().upper()

        if grade in d and credits > 0 and subject_name:

            grade_point = d[grade]

            sem_credits += credits

            sem_grade_points += credits * grade_point

            # Backlog analysis
            if grade == 'F':

                backlog_details.append({
                    "subject": subject_name,
                    "semester": sem,
                    "credits": credits
                })

        else:
            print("Invalid input. Please restart the program.")
            break

    else:

        if sem_credits > 0:

            SGPA = sem_grade_points / sem_credits

            semester_results.append({
                "semester": sem,
                "credits": sem_credits,
                "grade_points": sem_grade_points,
                "sgpa": SGPA
            })

            print("\nSemester SGPA:", round(SGPA, 2))

            continue

        else:
            print("No valid credits entered.")

    break


# CGPA and final analysis
if len(semester_results) == n:

    for sem in semester_results:

        total_credits += sem["credits"]

        total_grade_points += sem["grade_points"]

    CGPA = total_grade_points / total_credits

    print("\n========== FINAL REPORT ==========")

    # Semester results
    print("\nSEMESTER RESULTS")

    for sem in semester_results:

        print(
            "Semester:", sem["semester"],
            "| SGPA:", round(sem["sgpa"], 2)
        )

    # CGPA
    print("\nTotal Credits:", total_credits)

    print("Final CGPA:", round(CGPA, 2))

    # Backlog analysis
    print("\n========== BACKLOG ANALYSIS ==========")

    print("Total Backlogs:", len(backlog_details))

    if len(backlog_details) > 0:

        print("\nBacklog Subjects:")

        for item in backlog_details:

            print(
                "Subject:", item["subject"],
                "| Semester:", item["semester"],
                "| Credits:", item["credits"]
            )

    else:

        print("Congratulations! No backlogs.")

