Testing guidelines
==================

Testing is known to be even harder than writing original code. 

When testing one must think of: 
- how the code under test is supposed to run well 
- how the code under test may run with error
- how to expose behaviours above in test setup and checks?
- how to write test in a clean and understandable fashion? how to name tests?
- what conditions / arguments are most probable for the code under test?
- what happens in program outside code under test?

Checklist
----------

Best tests:
1. run in a continious integration system like Travis CI
2. cover large part of code under test, checked by codecov or similar system
3. cover all public methods/functions
4. have long names that expose test meaning (unless for very simple tests)
5. each test tests one little thing
6. are as simple and readable as they can get 
7. have clear separation of setup, call of code under test and check 
8. make good use of parametrisation, fixtures, dependency injection, mocks and monkey-patching
9. concentrate around practical, not fantasy situations  
10. include just a few integration, end-to-end tests
11. first aimed to control program structure before attempting to validate program results  
12. *something else?*

General  
-------

Takeaways from <https://pylonsproject.org/community-unit-testing-guidelines.html>:
- tests should be as simple as possible
- tests should be isolated
- each test method should test Just One Thing

TODO: add more here

Prior discussions
-----------------
- Flask testing: <https://github.com/mini-kep/frontend-app/issues/7>
- parsers testing: <https://github.com/mini-kep/parsers/issues/15>
- earlier on parsers testing: <https://github.com/mini-kep/parser-rosstat-kep/issues/24>

