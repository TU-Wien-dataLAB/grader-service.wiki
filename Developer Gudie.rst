
Welcome to the **Developer Guide** for `Grader Service <https://github.com/TU-Wien-dataLAB/Grader-Service>`_!

Developer Guide provides developers with comprehensive software information, which they utilize to understand, develop and interact with *Grader Service*.

Grader Service offers lecturers and students a well integrated teaching environment for data science, machine learning and programming classes.

.. image:: ./static/grader_index.gif

The application consists of three main components:

* **Grader Service** provides REST endpoints to create, read, update, delete and grade assignments. It also integrates a git service from which lecturers can pull and push to collaborate on the assignment creation and store student submissions.
* **Grader Labextension** implements a front-end view for students, tutors and instructors as well as a server extension that functions as a middleware between frontend and backend. Users can access the complete functionality of the grader service through the widgets and input extensions. Additionally it handles the local file system and repositories on the spawned JupyterHub servers to create, delete, pull and push files or directories.
* **Grader Convert** implements the generation of gradable notebooks, automatic grading of said notebooks and creation of feedback files and is a dependency of both the service and the extension.

Table of Contents
------------------

* `Installation <https://github.com/TU-Wien-dataLAB/Grader-Service/wiki/Installation>`_
* `Grader Labextension <https://github.com/TU-Wien-dataLAB/Grader-Service/wiki/Grader-Labextension>`_
* `Sphinx Documentation <https://github.com/TU-Wien-dataLAB/Grader-Service/wiki/Sphinx-Documentation>`_
