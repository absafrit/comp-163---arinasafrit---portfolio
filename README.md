Full_name = "Arina Safrit"
Student_email = "asafrit@ncat.edu"
Hometown = "Raleigh, NC"
Graduation_semester = "Spring 2029"
Major1 = "Computer Science"

Current_course_list = ["COMP 163", "MATH 131", "COMP 390", "BIOL 100"]
Completed_course_list = ["English", "Chemistry", "Statistics", "Physical Education", "World History"]
Credit_hours_list = [3, 3, 3, 4]
GPA_hisotry_list = [3.2, 3.5, 3.4, 3.1]

Emergency_contact = ("Husband", "Adam Safrit", "919-799-2948")
Home_address = ("389 Timber Street", "Raleigh", "NC", "27615")
Instagram_info = ("Instagram", "@arinaab", 165)
Twitter_info = ("Twitter", "@dogmom389", 135)
Birthday_info = ("Birthday", 2, 7, 1990)

current_skills_set = {"Python basics","", "Medical coding", "Problem solving", "Time management", "Crocheting"}
skills_to_learn_set = {"JavaScript", "Data structures", "Git", "Web design", "Using AI"}
career_interests_set = {"Software development", "Web development", "Data science", "AI development"}
Hobbies_set = {"Gaming", "Crocheting", "Reading", "Baking", "Traveling"}
Entertainment_backlog = {"The Sandman", "Bleach 1000 year war", "Virgin River", "Blacklist", "Doctor Who"}

course_credits_dic = {
    "COMP 163":Credit_hours_list[0], 
    "MATH 131":Credit_hours_list[1],
    "COMP 390":Credit_hours_list[2],
    "BIOL 100":Credit_hours_list[3]
    }
course_professors_dic = {
    "COMP 163":"Prof. Rhodes",
    "MATH 131":"Dr. Edoh", 
    "COMP 390":"Prof. Pioro",
    "BIOL 100":"Prof. Dickerson"
    }
course_rooms_dic = {
    "COMP 163":"Gibbs 327",
    "MATH 131":"Marteena 120",
    "COMP 390":"Online",
    "BIOL 100": "McNair 100"
    }
monthly_budget_dic = {
    "Food":400,
    "Entertainment":150,
    "Books":50,
    "Transportation":300}
study_hours_dic = {
    "Programming":10,
    "Math":6,
    "Technology ethics":4,
    "Biology":3}
Contact_directory_dic = {
    "{Emergency_contact[0]}":"{Emergency_contact[3]}",
    "Mom":"919-546-8924",
    "Academic Advisor":"336-334-5000"}

total_credit_hours = sum(Credit_hours_list)
cumulutive_gpa = (sum(GPA_hisotry_list)/4)
num_completed_courses = len(Completed_course_list)
total_weekly_study_hrs = sum(study_hours_dic.values())
academic_load = total_credit_hours+total_weekly_study_hrs
monthly_budget = sum(monthly_budget_dic.values())
daily_food_budget = (monthly_budget_dic["Food"]/30)
annual_budge = monthly_budget*12
study_cost_per_hr = monthly_budget_dic["Books"]/total_weekly_study_hrs

total_social_media_followers = Instagram_info[2]+Twitter_info[2]
skills_count_comparison = len(current_skills_set)/len(skills_to_learn_set)
contact_list_size = len(Contact_directory_dic)
entertain_backlog_siz = len(Entertainment_backlog)

print("================================================================")
print("              PERSONAL ACADEMIC & LIFE PORTFOLIO")
print("================================================================")
print(f"Student: {Full_name} | Email: {Student_email}")
print(f"From: {Hometown} | Graduating: {Graduation_semester}")
print(f"Major: {Major1}")
print()
print("=== ACADEMIC PROFILE ===")
print(f"Current Semester: {total_credit_hours} credits across {len(Current_course_list)} courses")
print(f"Cumulative GPA: {cumulutive_gpa:.2f}")
print(f"Weekly Study Time: {total_weekly_study_hrs} hours")
print(f"Academic Investment: ${study_cost_per_hr:.1f} per study hour")
print()
print(f"Current Courses:")
print(f"{Current_course_list[0]} - {course_credits_dic["COMP 163"]} credits - {course_professors_dic["COMP 163"]} - {course_rooms_dic["COMP 163"]}")
print(f"{Current_course_list[1]} - {course_credits_dic["MATH 131"]} credits - {course_professors_dic["MATH 131"]} - {course_rooms_dic["MATH 131"]}")
print(f"{Current_course_list[2]} - {course_credits_dic["COMP 390"]} credits - {course_professors_dic["COMP 390"]} - {course_rooms_dic["COMP 390"]}")
print(f"{Current_course_list[3]} - {course_credits_dic["BIOL 100"]} credits - {course_professors_dic["BIOL 100"]} - {course_rooms_dic["BIOL 100"]}")
print()
print("=== PERSONAL DEVELOPMENT ===")
print(f"Current Skills: {current_skills_set}")
print(f"Learning Goals: {skills_to_learn_set}")
print(f"Career Interests: {career_interests_set}")
print(f"Skills Currently Have: {len(current_skills_set)}")
print(f"Skills Want to Learn: {len(skills_to_learn_set)}")
print()
print("=== FINANCIAL OVERVIEW ===")
print(f"Monthly Budget: ${monthly_budget}")
print(f"Food: ${monthly_budget_dic["Food"]} (${daily_food_budget:.1f}/day)")
print(f"Entertainment: ${monthly_budget_dic["Entertainment"]}")
print(f"Books: ${monthly_budget_dic["Books"]}")
print(f"Transportation: ${monthly_budget_dic["Transportation"]}")
print(f"Annual Projection: ${annual_budge}")
print()
print("=== CONNECTIONS & CONTACTS ===")
print(f"Emergency Contact: {Emergency_contact[1]} ({Emergency_contact[0]}) - {Emergency_contact[2]})")
print(f"Home Address: {Home_address[0]}, {Home_address[1]}, {Home_address[2]} {Home_address[3]}")
print(f"Social Media Presence: {total_social_media_followers} followers across 2 platforms")
print(f"Key Contacts: {len(Contact_directory_dic)} people in directory")
print()
print("=== LIFE STATISTICS ===")
print(f"Total Courses Completed: {len(Completed_course_list)}")
print(f"Current Academic Load: {academic_load} weekly commitments")
print(f"Entertainment Backlog: {entertain_backlog_siz} items")
print(f"Current Hobbies: {len(Hobbies_set)} activities")
print("================================================================")
Footer
© 2025 GitHub, Inc.
Footer navigation
Terms
Privacy
Security
Status
C
