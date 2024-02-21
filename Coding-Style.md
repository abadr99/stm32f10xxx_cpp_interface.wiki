## Brief
We are following `Google C++` style guide, for more details see: https://google.github.io/styleguide/cppguide.html. We are using `cpplint - static code checker for C++` https://github.com/cpplint/cpplint in order to check if the pushed code is following the google C++ style guide or not.

## How to use?
`$ python3 tools/cpplint.py `

## Why we are using linters?
Linters play a crucial role in C++ development by helping developers write clean, consistent, and error-free code. Here are some key reasons why linters are important in C++:

**1) Code Quality:** Linters analyze your code for potential issues, inconsistencies, and bad practices. They enforce a set of coding standards, such as formatting conventions, naming conventions, and code organization, which improves the overall quality of your codebase. By adhering to a consistent coding style, your code becomes more readable and maintainable.

**2) Bug Prevention:** C++ is a complex language with various pitfalls and subtle bugs. Linters can detect potential bugs and programming errors by analyzing your code statically. They can identify common mistakes like uninitialized variables, unused variables or functions, potential memory leaks, and other unsafe coding patterns. By catching these issues early on, linters help prevent bugs and improve code reliability.

**3) Consistency and Team Collaboration:** Linters enforce a consistent coding style across the entire codebase, which is particularly important when multiple developers are working on the same project. By eliminating subjective differences in coding styles, linters make the code more readable and reduce confusion among team members. Consistent code also simplifies code reviews and makes it easier to understand and modify someone else's code.

**4) Best Practices:** Linters help enforce best practices and coding standards specific to C++. They can identify and flag constructs that are considered unsafe or error-prone, such as using certain language features that have known issues or suggesting more efficient alternatives. By following best practices, you can write code that is more efficient, secure, and maintainable.

**5) Improved Maintainability**: Linters contribute to the long-term maintainability of a codebase. By catching potential issues early and promoting good coding practices, they make it easier to understand, modify, and extend the code over time. This is particularly valuable in large projects where code changes can have unintended consequences if not carefully managed.