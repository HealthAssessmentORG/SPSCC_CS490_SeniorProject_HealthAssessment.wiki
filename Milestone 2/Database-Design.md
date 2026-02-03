The deliverable can be a Entity-Relation-Diagram (ERD), Database Schema documentation, a Data Dictionary, or something similar.
What I need to extract from the deliverable are:
> * Entity Relationships (entities/tables, primary keys, foreign keys)<br>
> * Constraints<br>
> * Basic information stored in tables (i.e., attributes)

[Link to the Form][form]

---

[[https://github.com/HealthAssessmentORG/SPSCC_CS490_SeniorProject_HealthAssessment/wiki/Milestone 2/database design v2.png]]

---

# Data Types & Form Fields

### SECTION I. DEMOGRAPHICS

Last Name, First Name
> The U.S. Web Design System and Department of Labor encourage supporting up to 128 characters per field for inclusivity, so we should do this as well

Middle Initial
> A single character

10-digit DoD ID Number
> 10-digit unsigned integer

Today's Date
> Will be entered as "form-filler-outer-filled-date" or some such <br>
> dd/mmm/yyyy we should preserve this format when displaying dates

Date of Birth
> "form-filler-outer-dob" <br>
> again preserve display format from the form

Gender
> Unfortunately the form is limited to Male and Female
> Would be nice to include an Other entry

Service Branch
> There are 8 checkbox options and and Other (List):

[form]: https://drive.google.com/file/d/1w3rzJKfNq4tTDIySMZywXVVW8d5RJV3k/view?usp=sharing