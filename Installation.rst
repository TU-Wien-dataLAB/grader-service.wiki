Installation requirements
---------------------------

Before installing the Grader Service on your machine, make sure to meet the following requirements:


.. code-block:: bash

    JupyterHub
    JupyterLab
    Python>=3.10
    pip
    Node.js>=12
    npm


Installing Grader Service
--------------------------

This repository contains the packages for the jupyter extensions and the grader service as well as grader-convert.

The grader service has only been tested on Unix/macOS operating systems.

This repository contains all the necessary packages for a full installation of the grader service.


* ``grader-convert``\ : A tool for converting notebooks to different formats (e.g. removing solution code, executing, etc.). It can be used as a command line tool but will mainly be called by the service. The conversion logic is based on `nbgrader <https://github.com/jupyter/nbgrader>`_.

.. code-block:: bash

    pip install grader-convert

* ``grader-labextension``\ : The JupyterLab plugin for interacting with the service. Provides the UI for instructors and students and manages the local git repositories for the assignments etc.

.. code-block:: bash

    pip install grader-labextension

* ``grader-service``\ : Manages students and instructors, files, grading and multiple lectures. It can be run as a standalone containerized service and can utilize a kubernetes cluster for grading assignments.

.. code-block:: bash

    pip install grader-service


Installing from Source
-----------------------

In order to locally install Grader Service make sure to clone this project on your machine or download `zip file <https://github.com/TU-Wien-dataLAB/Grader-Service/archive/refs/heads/main.zip/>`_

Local installation
^^^^^^^^^^^^^^^^^^

Once you have your local copy of Grader Service repository navigate to ``graderservice`` directory  and run:

.. code-block:: bash

   pip install -r ./grader_convert/requirements.txt
   pip install --no-use-pep517 ./grader_convert

   pip install -r ./grader_labextension/requirements.txt
   pip install ./grader_labextension

   pip install -r ./grader_service/requirements.txt
   pip install --no-use-pep517 ./grader_service


To install ``grader-labextension`` in development mode and contribute to it, follow instructions in section :ref:`Grader Labextension Development Install <grader-labextension-dev-install>`.

Installation Scripts
---------------------

Alternatively you can use installation scripts which you can find in ``examples/dev_environment`` directory. This directory provides you with local development environment and and servers
as a guide for more complex setups. The bash scripts have to be run in the ``dev_environment`` directory.

It contains four bash files:

* ``install.sh``: Sets up a virtual environment in the directory and install the necessary dependencies. Also creates the directories for the grader service.
* ``run_hub.sh``: Start a JupyterHub instance with the config provided in ``jupyter_hub_config.py``.
* ``run_service.sh``: Start a grader service instance with the config provided in ``grader_service_config.py``.
* ``clean.sh``: Cleans up the directories created in ``install.sh`` and other auxiliary files. Does not delete the virtual environment.

In order to install Grader Service navigate to folder ``examples/dev_environment``. Make sure to run installation script by running command line ``bash ./install.sh``.
Installation script creates a virtual enviroment and installs all needed packages in it.

To start JuypterHub, run ``bash ./run_hub.sh`` in the command line. JupyterHub instance will be running at ``http://localhost:8080``.

To connect JupyterHub to Grader Service open a separate terminal and run following command line:  ``bash ./run_service.sh``. Once shell script was run, Grader Service automatically connects to Jupyterhub.
Grader Service runs at ``http://127.0.0.1:4010``.
