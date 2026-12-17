SPARKL / SHISUI — TASK 3, SUBTASK 2
Monthly and Yearly Attendance Views

Files:
- SparkL_Task3_Subtask2_Attendance_Views.html : complete working prototype
- task2_students_source.json : source student records retained from the linked Task 2 dataset

What this subtask provides:
- Student selection and centre filtering using the existing student UIDs.
- Academic-year selection.
- Monthly and yearly attendance views.
- Clear Present/Absent (attended/missed) session representation.
- Monthly and yearly totals calculated from dated attendance entries.
- A helpful empty state when the selected month or year has no entries.
- Month choices include months with zero entries, so the empty state can be checked.
- Attendance entries added in the prototype are saved in the same browser using localStorage.
- New attendance dates are checked against the selected academic-year label (start year and following year).

Data notes:
- Existing Task 2 student identities, centre mappings and academic records are retained.
- Only the dated attendance entries supplied in the source dataset contribute to the displayed totals.
- This is a simulated front-end prototype. Browser localStorage is local to that browser/device.
- Academic-year boundaries should be confirmed against the project's official convention before production use.
