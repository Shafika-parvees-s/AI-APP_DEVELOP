# College FAQ Helper – Units of Work

## Project Overview

The College FAQ Helper project is divided into four small units of work. Each unit can be built and tested separately.

## Unit 1: Web Page, Input Checks and Health Page

**Requirement IDs:** R1, R6

**Build Order:** 1

**Tasks:**
- Create the main College FAQ Helper web page.
- Add a question input box.
- Add a submit button.
- Check and reject empty questions.
- Create a health-check page or endpoint.
- Make sure the Flask application runs correctly.

**How We Will Check It:**
- The web page opens successfully.
- Users can enter a question.
- Empty questions are rejected.
- The health-check endpoint responds correctly.
- Requirements R1 and R6 pass their tests.

## Unit 2: Find the Correct FAQ Section

**Requirement ID:** R2

**Build Order:** 2

**Tasks:**
- Read the FAQ data.
- Process the user's question.
- Search for the relevant FAQ section.
- Return the matching FAQ section.
- Handle questions where no matching section is found.

**How We Will Check It:**
- FAQ data loads correctly.
- The correct section is found for a question.
- No-match cases are handled.
- Search tests pass.

## Unit 3: AI Answer Generation and Source

**Requirement IDs:** R2, R5

**Build Order:** 3

**Tasks:**
- Connect the AI model.
- Send the retrieved FAQ section to the AI.
- Generate an answer using only the provided FAQ information.
- Display the answer to the user.
- Show the source FAQ section.

**How We Will Check It:**
- The AI receives the retrieved FAQ section.
- The answer is based only on the provided information.
- The source is displayed.
- Answer generation works correctly.

## Unit 4: Unknown Questions and Error Handling

**Requirement IDs:** R3, R4

**Build Order:** 4

**Tasks:**
- Handle questions with no matching FAQ section.
- Display a suitable message for unknown questions.
- Handle AI/API failures.
- Handle empty or invalid AI responses.
- Prevent unsupported answers.
- Display clear error messages.

**How We Will Check It:**
- Unknown questions receive an appropriate response.
- AI failures do not crash the application.
- Clear error messages are displayed.
- The application respects its limitations.
- Requirements R3 and R4 pass their tests.

## Build Order and Dependencies

1. U1 – Web Page, Input Checks and Health Page
2. U2 – Find the Correct FAQ Section
3. U3 – AI Answer Generation and Source
4. U4 – Unknown Questions and Error Handling

**Dependencies:**
- U2 depends on U1.
- U3 depends on U2 because the AI needs the FAQ section found by the search unit.
- U4 depends on the earlier units.

## Bolt Cycle

Each unit will follow this cycle:

1. Plan
2. Build
3. Test
4. Review
5. Save

## Final Checklist

- [ ] All approved requirements are included in the four units.
- [ ] Each unit has a clear build order.
- [ ] Each unit has a way to check whether it works.
- [ ] Four GitHub Issues are created.
- [ ] The units plan is reviewed and approved.