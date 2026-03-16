# Database Table Design

[form]: https://drive.google.com/file/d/1w3rzJKfNq4tTDIySMZywXVVW8d5RJV3k/view?usp=sharing

dbo.ASSESSMENT
> assessment_id | primary key, identifies the specific form <br>
> run_id | foreign key for rest of the program <br>
> deployer_id | foreign key for dbo.DEPLOYER table, used to get DoD ID <br>
> form_type_observed | unknown <br>
> form_version_observed | unkonwn <br>
> event_date | unkown <br>

change it to have a foreign key

dbo.DEPLOYER
> deployer_id | primary key identifies specific deployer <br>
> dod_id | DoD ID for deployer <br>

change it to provider, set up like deployer
dbo.PROVIDER_REVIEW
> assessment_id | foreign key identifies specific form <br>
> provider_name |  <br>
> certify_date |  <br>
> provider_title |  <br>
> provider_signature |  <br>

change to have foreign key
change to DEPLOYER_RESPONSE
dbo.RESPONSE
> response_id | primary key <br>
> assessment_id | foreign key identifies specific form <br>
change to question id, foreign key to another table <br>
> question_code | unknown <br>
> field_name | unknown <br>
> value_raw | unknown <br>
> value_norm | unknown <br>

to be created
dbo.PROVIDER_RESPONSE
> response_id | primary key <br>
> assessment_id | foreign key identifies specific form <br>
> question_id | foreign key <br>

---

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