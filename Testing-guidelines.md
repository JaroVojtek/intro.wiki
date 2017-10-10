Testing guidelines
==================

These guidelines cover unit tests (being) developped at various parts of ```mini-kep``` project.

We do not have functional (eg selenium) or load tests, which may have slightly different logic 
or requirements in some aspects. 

Introduction
------------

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
1. run quick and often
2. use a continious integration system like Travis CI and coveraqge metrics like codecov 
3. cover at least all public methods/functions
4. have long names that expose test meaning (unless for very simple tests)
5. are as simple and readable as they can get 
6. each test tests one thing and has one assert per test
7. have clear separation of setup, call of code under test and check 
8. make good use of parametrisation, fixtures, dependency injection, mocks and monkey-patching
9. concentrate around practical, not fantasy situations  
10. include just a few integration, end-to-end tests
11. first aimed to control program structure before attempting to prove code is correct in many other aspects
12. *something else?*

Learning
--------
Basic testing in python :
- <http://docs.python-guide.org/en/latest/writing/tests/>

Takeaways from <https://pylonsproject.org/community-unit-testing-guidelines.html>:
- tests should be as simple as possible
- tests should be isolated
- each test method should test Just One Thing

TODO: 
- testing is not the best techniche to ensure code quality
- testing 
- links to frelance testers
- disclaimer (selenium/application automation tests)

Prior discussions
-----------------
- Flask testing: <https://github.com/mini-kep/frontend-app/issues/7>
- parsers testing: <https://github.com/mini-kep/parsers/issues/15>
- earlier on parsers testing: <https://github.com/mini-kep/parser-rosstat-kep/issues/24>


Contributors 
------------
- ...
- [Sergey Alexeev](https://www.upwork.com/freelancers/~013cff3deed9987cf5)


Lots of good professional advice specifically in testing comes from:
- [Alexey Kryukov](https://www.upwork.com/fl/alexey) 
- [Eduard Bagrov - SYP Agency](https://www.upwork.com/freelancers/~01ce161462df65feaa) 

These people really know what they are doing and can help solving your testing problems too. 
