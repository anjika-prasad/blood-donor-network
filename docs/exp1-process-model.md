##
Title: Blood Donor Network

1.Experiment-1: Analysis and identification of suitable process models

Date: Dec 9, 2026

2\. Aim : To analyse the characteristics of the team's project and select, with written justification, the most suitable software process model.

3\. Tools used: MS Word, MS Excel

4\. Brief theory: A process model is the set of steps, their order and output that a team follows to build a software. Every project requires a different model. Choosing the right model is detrimental and depends on how stable the requirements are, how risky the project is and how often users can give feedback. We have learnt about 14 process models in 5 broad categories namely Classical, Incremental, Evolutionary, Specialized and Unified Process Model

| **Model**   | **In short**                               | **Best for**                     | **Weak point**                      |
|-------------|--------------------------------------------|----------------------------------|-------------------------------------|
| Waterfall   | One pass, phase by phase                   | Fixed requirements               | Hard to change                      |
| V-Model     | Waterfall with testing for each phase      | Safety-critical systems          | Changes are costly                  |
| Incremental | Delivered feature by feature               | Known core, early delivery       | Needs architecture planned up front |
| Prototyping | Build a mock-up to clarify needs           | Unclear UI or requirements       | Mock-up mistaken for the product    |
| Spiral      | Repeated cycles with risk analysis         | Large, risky projects            | Too heavy for small ones            |
| RUP         | Iterative, driven by use cases             | Object-oriented, documented work | Heavy for small teams               |
| Scrum       | Short sprints with regular feedback        | Changing requirements            | Fixed scope and price               |
| XP          | Agile plus pair programming and test-first | Small co-located teams           | Large distributed teams             |
| Kanban      | Continuous flow with work limits           | Support and maintenance          | Fixed release dates                 |

5\. Procedure:

1.  Describe the project in one paragraph: its users, the problem it solves and the main features.

2.  Rate the project on six factors, each from 1 (low) to 5 (high): requirement clarity, expected requirement change, technical risk, need for early delivery, availability of users for feedback, and need for formal documentation or compliance.

3.  Shortlist four to six models from the table above.

4.  Agree on weights for the selection criteria as a team. The weights must add up to 100.

5.  Score each model from 1 to 5 against each criterion, for this project specifically.

6.  Calculate the weighted score of each model in Calc or Excel: weighted score = Σ (weight × score) ÷ 100.

7.  Select the model with the best score. If two are close, combine them and explain how (for example, Scrum with a prototyping sprint).

8.  Tailor the model to your project.

9.  Write the report using the template below and commit it to the team repository as docs/exp1-process-model.md.

6\. Outputs:

**Project Description:**

Blood Donor Network connects donors, hospitals and blood banks so that blood can be found quickly in an emergency. Hospitals raise requests, the system matches eligible donors by blood group and distance, and an SMS service alerts them. Donors register and respond to requests, and blood banks record donations and report available stock. Its main users are donors, hospital staff and blood banks

**Project characteristics:**

| **Factor**                   | **Rating** | **Reason**                                                                 |
|------------------------------|------------|----------------------------------------------------------------------------|
| Requirement clarity          | 3          | The basic flow is clear, but matching and escalation rules aren't settled. |
| Expected requirement change  | 4          | Donor and hospital feedback will likely change alerts and matching.        |
| Technical risk               | 4          | Wrong matches, failed SMS and privacy leaks could cause harm.              |
| Need for early delivery      | 3          | An early version helps, but there's no fixed launch date.                  |
| Availability of users        | 3          | Student donors are easy to reach, hospital staff less so.                  |
| Documentation and compliance | 4          | Health data and donor eligibility need traceable records.                  |

**Models considered**

> Waterfall runs each phase once, in order, so late changes are hard.
>
> V-Model pairs each development phase with a level of testing.
>
> Incremental delivers the system in planned sets of features.
>
> Spiral repeats cycles built around risk analysis.
>
> Prototyping uses a quick mock-up to clarify unclear requirements.
>
> Scrum delivers working increments in short sprints with regular feedback.

**Weighted decision matrix:**

Blood Donor Network's requirements will likely change as donors and hospitals try the system, especially the matching and alert rules. A basic request-and-match version would be useful early. Donors are easy to reach for feedback, but hospital and blood bank staff are harder to get hold of. Documentation and compliance needs are fairly high because the system handles health data and donor eligibility, and the risk is significant, since a wrong match, a failed SMS or leaked donor details could cause real harm.

| **Criterion**                  | **Weight** | **Waterfall** | **V-Model** | **Incremental** | **Spiral** | **Prototyping** | **Scrum** |
|--------------------------------|------------|---------------|-------------|-----------------|------------|-----------------|-----------|
| Handles changing requirements  | 20         | 1             | 1           | 3               | 4          | 4               | 5         |
| Early working release          | 15         | 1             | 1           | 4               | 2          | 2               | 5         |
| Frequent user feedback         | 15         | 1             | 1           | 3               | 3          | 5               | 5         |
| Risk control                   | 25         | 2             | 3           | 3               | 5          | 3               | 4         |
| Fits a 4-person student team   | 10         | 4             | 3           | 4               | 2          | 3               | 4         |
| Documentation and traceability | 15         | 5             | 5           | 3               | 4          | 2               | 2         |
| **Weighted score (out of 5)**  | **100**    | **2.15**      | **2.30**    | **3.25**        | **3.60**   | **3.20**        | **4.20**  |

**Decision:** Scrum scores the highest in the matrix with 4.20 followed by spiral (3.60) so Blood donor network will use Scrum with two week sprints combined with a Sprial-style risk review at the start of each sprint.

- Requirements will change. Matching and alert rules can be adjusted after each sprint as donors and hospitals respond.

- Something usable comes early. A basic request-and-match flow can be working in the first few sprints.

- Feedback is regular. Student donors are easy to reach, so each sprint review can include them.

- Risks get checked repeatedly. Wrong matches, failed SMS alerts and donor privacy are reviewed every sprint.

**Tailoring**

- **Iteration length:** two weeks.

- **Ceremonies:** sprint planning, two or three short stand-ups a week, sprint review and retrospective, with a risk review during planning.

- **Artefacts:** product backlog, sprint backlog, working increment, risk list and the diagrams and documents for Experiments 2–10.

- **Tools:** GitHub and GitHub Projects, Modelio, draw.io, ProjectLibre, MySQL Workbench and LibreOffice Calc.

**Risks and mitigation**

| **Risk**                        | **How we'll reduce it**                                       |
|---------------------------------|---------------------------------------------------------------|
| Documentation falls behind      | Updating it is part of the definition of done.                |
| Hospital staff aren't available | Use donor feedback and conduct monthly survey with the staff. |
| Wrong matches or privacy leaks  | Test matching rules, restrict access.                         |

7\. Result: Analysed the Blood Donor Network project on six characteristics and compared six process models using a weighted decision matrix. Scrum scored highest with 4.20 out of 5, followed by Spiral at 3.60. We therefore selected Scrum with two-week sprints and a Spiral-style risk review in each sprint, to handle changing requirements while keeping matching accuracy and donor privacy in check.

8\. Repository link: https://github.com/anjika-prasad/blood-donor-network.git

9\. AI-use declaration: Used claude to recommend a project and refactor ratings for decisions and tailoring of process according to project.

10.Viva questions

1.  Why is the waterfall model a poor fit for most web applications today? Web requirements change often, and waterfall shows users nothing until late, so changes are costly.

2.  How does the V-Model link each development phase to a test level? Requirements pair with acceptance testing, system design with system testing, architecture with integration testing and module design with unit testing.

3.  What is the difference between incremental and iterative development? Incremental adds new features piece by piece, while iterative refines the same product through repeated cycles.

4.  Why is risk analysis central to the spiral model? Each spiral cycle identifies and reduces the biggest risks before more money and effort go into building.

5.  When should a prototype be thrown away rather than evolved? Throw it away when it was built quickly just to clarify requirements and its code or design isn't fit for production

6.  Name the three Scrum roles, the five events and the three artefacts. Roles: Product Owner, Scrum Master, Developers. Events: Sprint, Sprint Planning, Daily Scrum, Sprint Review, Sprint Retrospective. Artefacts: Product Backlog, Sprint Backlog, Increment.

7.  Which XP practices support quality, and how? Test-first catches defects early, pair programming reviews code as it's written, continuous integration exposes integration errors, and refactoring keeps code clean.

8.  Can a team combine two process models? Give an example. Yes, for example Scrum for sprints with Spiral's risk review, as in our Blood Donor Network.