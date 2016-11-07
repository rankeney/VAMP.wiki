# Code Coverage

Code coverage, sometimes called software coverage or test coverage, is a measure of the degree to which the source code of a program is tested by a given test suite.

A code coverage tool like VAMP is used to instrument the source code, modifying the code by inserting markers to flag when lines of code are entered, branches are taken, or decisions are made.

Code coverage analysis is an iterative process in which:

*     Tests are written to test the software requirements.
*     The instrumented code is built and executed.
*     The suite of tests is performed.
*     Information collected from these markers is downloaded and analyzed.
*     Based on this analysis, either additional tests are written to increase code coverage, or the code is modified.

 
# Coverage Metrics

The types of coverage metrics handled by VAMP are described as follows:
 
## Statement Coverage

This metric is used to determine if each statement in the program has been executed. VAMP supports two types of statement coverage. For each executable statement, VAMP can indicate if the statement was executed, or VAMP can indicate how many times that statement was executed. The latter type requires more memory, but can be useful for profiling program execution.

## Branch Coverage

This metric is used to determine if each possible decision branch of a control structure has been executed. For example, have both the true and false condition of each if statement been executed? Has each case statement within a switch statement been executed?
 
## Condition Coverage

This metric is used to determine if each Boolean sub-expression has evaluated to both true and false.

## Modified Condition/Decision Coverage

This metric is used in safety-critical avionics software categorized as Level A software in the RTCA DO-178B and DO-178C standards. It is also highly recommended for ASIL D in part 6 of the ISO 26262 automotive standard. Modified Condition/Decision Coverage (abbreviated MC/DC or MCDC) requires the following criteria be met:

*     Every point of entry and exit in the program has been invoked at least once
*     Every condition in a decision in the program has taken on all possible outcomes at least once
*     Every decision in the program has taken on all possible outcomes at least once
*     Each condition in a decision has been shown to independently affect that decision's outcome

A condition is shown to independently affect a decision's outcome by varying just that condition while holding fixed all other possible conditions.
