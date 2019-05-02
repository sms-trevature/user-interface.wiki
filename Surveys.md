# Survey-Creator Component
## Purpose
The Survey-Creator Component is utilized to provide an easily navigatable survey creator.
This is mainly utilized to create custom survey templates.

## Issues
This component was complex in some aspects. There is also a vast amount of overloading.
No current issues with implementation. 

## Future Iterations
This component could utilize some better interaction with the client. Possibilities include
moving the client to another component after the survey has been created.

## Technologies
You will need Bootstrap to get the proper visuals for the component.

# Survey-Grid Component (Template)
## Purpose
This component is designed to view all the survey templates.  This will also generate the survey from
the existing templates.

## Issues
Whenever you want to regenerate a survey from the template you need to also push the survey question
conjunction. This is for all survey question conjunctions. Currently, the survey template
(when the window is minimized), stacks the input text boxes on top of each other, making the formatting look unprofessional.

## Future Iterations
There could be better optimizations to the existing code.

## Technologies
You will need Bootstrap to get the proper visuals for this component.

# Survey-List Component
## Purpose
This component is to show the ready to be assigned surveys. You can assign surveys by cohort, status,
or email. This component shows respondents and can also generate graphs based on response data.

## Issues
When you assign via different groups there may be duplicate emails.  Avoid duplication on email sending.
The generation of graphs is a complex nested loop.

## Future Iterations
Optimize the algorithm for generating groups or changing the model within the database.

## Technologies
This component requires ng2-charts and bootstrap.

# Assign-Survey Component
## Purpose
Any survey that has been assigned will be visible within this component. You can answer your surveys
in this component as well.

## Issues
Had to implement new input types for example radio buttons, checkboxes, input text boxes.  Had to have loop
of answers within a loop of questions. Hard to get back responses.

## Future Iterations
Optimization of code to generate a response from the client.  Try to utilize Angular survey dependency.

## Technologies
You need bootstrap to visualize this component properly.