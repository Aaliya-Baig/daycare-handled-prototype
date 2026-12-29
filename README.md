# Daycare Handled: Childcare Search Made Easy (Figma Prototype)

![Daycare Handled](images/00-cover.jpg)

A web app concept that helps parents find licensed daycares near them, see real seat availability, and enrol or join a waitlist online, instead of calling centres one by one. Daycares get their own side of the app to register and list their programs and vacancies.

**Tools:** Figma, design thinking, Agile/Scrum
**Context:** Team 1 project, Women in Technology program (ACCES Employment with TD), 2025. Built in 3 weeks.

🎨 [Open the Figma prototype](https://www.figma.com/design/0Gge5lHDb1XDYnMUULNSL8/Daycare-Handled-Prototype?node-id=0-1&t=xvNceF9zRkX2QsHW-1)

## My role

- **Co-led the project and served as Scrum Master:** planned the work, ran team check-ins and kept the project on schedule
- **Designed the full Figma prototype:** every screen for both parents and daycares, and the clickable flow between them

---

## The problem

Parents looking for childcare have to search many websites and call centre after centre to find out whether a seat is available. They often join several waitlists without knowing where they stand.

## The solution

| For parents | For daycares |
|---|---|
| **Search** licensed daycares by city or postal code | **Register** the daycare with licence number, contact person and hours |
| **Filter** by facility type, CWELCC participation, fee subsidy, languages and start date | **List programs** with type, capacity, vacancy and fees |
| **Compare** programs, capacity, staff languages and dietary options | **Upload** licence documents, safety certificates and photos |
| **Enrol** when seats are open, or **join the waitlist** when they are not | |
| **Get notified** when a spot opens | |

---

## How we got there: design thinking

We used a five-stage design thinking canvas to move from broad problems to one idea worth prototyping.

| Stage | What we did |
|---|---|
| **Engage** | Listed problems people around us face, including finding a nearby daycare, comparing loans, settling in as a newcomer and planning meals |
| **Synthesize** | Asked who the user is, whether they would pay, how we would get the data, what already exists and what our unique value would be |
| **Ideate** | Shortlisted two ideas: a nearby daycare finder and a meal kit app |
| **Create** | Chose the daycare finder, mapped the user flow and site map, then built the prototype |
| **Evaluate** | Reviewed the prototype as a team: what went well, what to stop, and how to improve |

![Design thinking canvas](images/01-design-thinking-canvas.png)

## User flow and site map

**Parent journey:** sign in → search by location → see all daycares in the area → open a daycare's details → fill in the application form → submit → see their place on the waitlist

**Site map:** home, about, daycare listings (list view and map view with Google Maps), daycare details, enrolment, payment, contact, and an AI chatbot that answers parents' questions in plain language

![User flow and site map](images/02-user-flow-and-sitemap.png)

---

## Prototype screens

*Daycare names, addresses and testimonials in the screens are sample content.*

### Parent side

**Home:** search by city or postal code, with what the app offers and why parents can trust it
![Home](images/04-home.png)

**Search and filters:** facility type, CWELCC participation, fee subsidy, languages, location and available date, with sorting by name, distance or rating
![Search and filters](images/05-search-and-filters.png)

**Daycare details:** about, program capacity, staff languages, dietary services, gallery, open seats, and buttons to register or join the waitlist
![Daycare details](images/06-daycare-details.png)

| Waitlist form | Enrolment form |
|---|---|
| ![Waitlist form](images/08-waitlist-form.png) | ![Enrolment form](images/09-enrol-form.png) |

| Login | About | Contact |
|---|---|---|
| ![Login](images/03-login.png) | ![About](images/07-about.png) | ![Contact](images/10-contact.png) |

### Daycare side

**Daycare registration:** basic info, location and hours, description and dietary services, compliance documents and gallery, and programs offered with capacity, vacancy and fees
![Daycare registration](images/11-daycare-registration.png)

📄 Full-size screens: [parent interface (PDF)](prototype/parent-interface-screens.pdf) · [daycare interface (PDF)](prototype/daycare-interface-screens.pdf)

---

## Requirements

*Documented after the program from our user flow and prototype, as epics and user stories.*

**Epic 1: Search and compare**
- As a parent, I want to search by city or postal code so that I only see daycares I can realistically use.
- As a parent, I want to filter by CWELCC participation and fee subsidy so that I can find care I can afford.
- As a parent, I want to see program capacity, staff languages and dietary options so that I can choose the right fit for my child.

**Epic 2: Enrol and waitlist**
- As a parent, I want to see how many seats are open so that I know my chances before applying.
- As a parent, I want to enrol online when seats are open so that I don't have to call the centre.
- As a parent, I want to join the waitlist when there are no seats and be notified when a spot opens so that I don't miss it.

**Epic 3: Daycare listings**
- As a daycare, I want to register with my licence and documents so that parents know my centre is verified.
- As a daycare, I want to list my programs with capacity, vacancy and fees so that parents see accurate availability.

*Example acceptance criteria (Epic 2):* when a daycare shows 0 open seats, the details page hides enrolment and shows a "Join Waitlist" button; when the parent submits a complete waitlist form, the app confirms the submission.

## What I learned

- Narrowing many problems down to one, using clear questions (who is the user, would they pay, where would the data come from), saves time before any design work starts.
- Mapping the user flow and site map first made the prototype faster to build, because every screen already had a purpose.
- Designing for two users (parents and daycares) showed me that a marketplace only works if both sides get value.
- Short, regular check-ins kept a 3-week team project on track.
