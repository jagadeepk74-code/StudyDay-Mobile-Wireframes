# StudyDay

## Project overview

StudyDay is a low-fidelity mobile planner for secondary-school students. It helps a student capture an assignment, see what is due today and mark work complete. The concept and sample assignments were chosen for this exercise.

The prototype covers adding, viewing, editing and completing tasks. Accounts, grades, reminders, sharing and school integrations are outside this first exploration.

## Basic user research

### Method

This is desk research using published studies of secondary-school homework management and a mobile planner design case study. No interviews or usability sessions were conducted for this project. The sources inform the hypotheses below. The interface and personas still need validation with students.

### Evidence and design implications

| Evidence | Design implication to test |
| --- | --- |
| Xu’s survey of 1,895 US eighth- and eleventh-grade students found that homework time management varied mainly at the student level. It was associated with several factors, including students’ initiative in arranging their study environment. [1] | Let students manage their own list and choose a due date. Test whether a short form is useful in their actual routines. |
| Ziegler and Opdenakker studied 566 first-year secondary students. Effort regulation showed the strongest negative association with procrastination among the predictors studied. [2] | Try a small daily list and visible completion status. The study does not establish that a task list reduces procrastination. |
| A designer’s student-planner case study reports that students used a mix of paper and digital planners and that established routines took time to develop. The article does not provide a representative sample. [3] | Keep the first version focused on quick entry. Ask students what tools they already use and where a new planner would fit. |

The studies address homework behavior and include different school contexts. They do not validate a particular mobile interface or establish causation. The case study is a practitioner account. The following needs are design hypotheses.

### Needs to validate

* Capture an assignment quickly while its details are fresh.
* See the due date and subject at a glance.
* Find unfinished work and review completed tasks.
* Correct a task or undo completion without losing it.

## Proto-personas

These fictional profiles are starting points for research. They are not descriptions of interviewed participants.

### Maya · The quick capture student

Maya is 15 and has several assignments from different classes. She wants to record a new task between lessons. She may forget details if entry takes too long.

* She wants to save a title, subject and due date in a few steps.
* She may use a phone briefly between classes.
* Ask which details she can enter immediately and which are better left optional.

### Jordan · The list reviewer

Jordan is 17 and likes reviewing a checklist after school. He wants to distinguish work due today from work due later and be able to correct an accidental check.

* He wants to review upcoming assignments and keep the list accurate.
* He may review tasks at home with limited time.
* Test whether grouping by date makes it easy to find the next assignment.

## User flows

### Add an assignment

Today → Add task → enter title and subject → Choose due date → Confirm date → Save task → Today or Tasks.

If a required field is empty, Save task remains unavailable. The date sheet can be cancelled without changing the draft. Estimated time is optional.

### Review and complete

Today or Tasks → select an assignment → Task details → Mark complete → completed task details. Tasks → Done shows completed assignments. Undo completion returns the task to the open list.

The list checkbox also toggles completion. The browser prototype provides an Undo action after a change.

### Edit an assignment

Task details → Edit task → update fields → Save changes → Task details. Back leaves the saved task unchanged.

### Empty state

Today with no tasks due → Nothing due today → Add task. Tasks also shows an empty message when the selected list has no items.

## Design thinking

### Empathize

Review published homework-management research and a practitioner account. Record uncertainties about capture habits, existing tools and how students choose priorities.

### Define

How might we help a student capture an assignment and see what needs attention today with minimal effort?

### Ideate

Consider a calendar-first view, a subject-first view and a daily list. Start with a daily list because it makes the due-today question visible in the first screen. Test that choice against students’ existing routines. Keep time estimates optional to reduce required entry.

### Prototype

Use grayscale, simple borders and text labels to focus on structure. The screens use a 390 × 844 frame, repeated task rows, a two-tab task list and a date sheet. The date and assignments are sample content. A clear completion label and reversible action support recovery.

Controls use text as well as visual state. The design aims for generous touch areas and visible focus in the browser prototype. Check target sizing, zoom, contrast and screen-reader behavior during implementation. W3C guidance informed this consideration. [4]

### Test next

Run 4–6 short, moderated sessions with students from the intended age range. Follow the relevant school and guardian consent requirements and collect only necessary notes. Ask participants to use fictional assignments.

1. Ask how they currently record and review homework.
2. Ask them to add a Science assignment due tomorrow.
3. Ask them to find it, change the date and mark it complete.
4. Ask them to find the completed item and undo completion.
5. Ask what they expected at each step and what felt unclear.

Record task success, wrong turns, requests for help and comments. Treat a task as successful when the participant finishes without a hint. Investigate repeated trouble before revising the flow. This plan has not yet been run.

## Reviewing the files

Open **StudyDay Prototype.html** in a browser for the interactive walkthrough. Use Reset walkthrough to restore the sample data. The prototype stores changes only for the current page session.

Open **StudyDay Wireframes.svg** to review the full screen board. The Figma package contains individual SVG screens for direct import and a desktop development-plugin builder for native editable frames and links.

The linked Figma walkthrough starts with 01, then 02, 03, 04, 05 and 06. Open the Read chapter 4 row to explore details, editing and completion. The Figma links use fixed sample states and simulate text entry with the entered screen. Other task rows are illustrative in that walkthrough. The browser prototype allows entry and editing for all sample tasks.

The tutorial link supplied with the task could not be opened by the available web search tool. The design follows the stated task requirements.

## Sources

1. Jianzhong Xu, *Predicting homework time management at the secondary school level: A multilevel analysis*, 2010. [Published study](https://doi.org/10.1016/j.lindif.2009.11.001)
2. Niklas Ziegler and Marie-Christine Opdenakker, *The development of academic procrastination in first-year secondary education students*, 2018. [Published study](https://doi.org/10.1016/j.lindif.2018.04.009)
3. Alex Lund, *Designing ScheduleQuest*, 2018. [Practitioner case study](https://medium.com/mrtailsdesign/designing-schedulequest-ed62f5b35da2)
4. W3C, *Understanding Success Criterion 2.5.8 Target Size (Minimum)*. [Accessibility guidance](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum)

## Figma reference

The builder uses Figma’s development plugin API to create frames, text and prototype links. [Plugin quickstart](https://developers.figma.com/docs/plugins/plugin-quickstart-guide/) · [Prototype reactions](https://developers.figma.com/docs/plugins/api/properties/nodes-reactions/)
