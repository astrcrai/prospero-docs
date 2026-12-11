.. _responsible-ai-agents:

Responsible use of AI agents
============================

AI coding assistants are increasingly *agentic*: rather than just suggesting
code, tools such as Claude Code, OpenAI Codex CLI, Gemini CLI, GitHub Copilot's
agent mode, Cursor and Aider can run shell commands, edit files, compile code
and submit jobs on your behalf. Used well, they can save a great deal of time.
Used carelessly on a shared facility like Prospero, they can waste compute
time, contravene the conditions of use, expose or delete data, and disrupt other users.

This page explains how to use these tools responsibly on Prospero. It applies
whether the agent runs on Prospero itself, or on your own computer and connects
to Prospero over SSH.

.. IMPORTANT::

   **You are responsible for everything an agent does under your account.**
   Any command an agent runs is treated exactly as if you had typed it
   yourself. Prospero's :doc:`conditions of use <policies>` and the university's
   IT policy apply in full. "The AI did it" is not an excuse!


Golden rules
----------------

1. **Never give an agent access to a directory with source code or critical data** unless the code/data are securely backed up, for example on an external respository such as Github.
2.  **Never let an agent run heavy work on the login node.** Builds, test
   suites, data processing and model inference must go through
   :doc:`SLURM <slurm-index>`, just as they would if you were working by hand.
3. **Review every job script before it is submitted.** Check the partition,
   number of nodes and cores, memory, GPUs and time limit.
4. **Do not run agents in fully autonomous ("skip permissions") mode on
   Prospero.** Keep the agent asking for approval before it runs commands.
5. **Do not give an agent data it should not see.** Many agents send the files
   they read to a cloud service. Never expose personal data, confidential or
   licensed data, or credentials.
6. **Check the results.** You remain responsible for the correctness and
   integrity of your research.


Where to run the agent
----------------------

Where possible, **run the agent on your own computer, working on a local copy
of your code**. Use Git to move changes to Prospero, and submit and monitor
jobs yourself. This keeps the agent away from the shared filesystem and other
users' work, and keeps the load off the login node.

If you do run an agent on Prospero:

* The agent program itself is fairly lightweight and may run on login3, but
  **anything heavy that it launches must not**. Agents like to "just try"
  ``make``, ``pytest``, ``python analysis.py`` or ``pip install`` directly.
  On Prospero, these must be run inside an :doc:`interactive job
  <slurm-interactive-jobs>` or a batch job.
* A convenient approach is to start the agent *inside* an interactive job, so
  that everything it runs uses resources allocated to you, for example:

  .. code-block:: bash

     srun --partition=test --ntasks=1 --cpus-per-task=4 \
          --time=01:00:00 --pty bash

  Note that compute nodes may not have internet access, so agents that rely
  on a cloud service may not work there.
* Editor-based agents that connect through VS Code's *Remote - SSH* extension
  (or similar) install a server process on the login node. Close these
  sessions when you have finished, rather than leaving them running for days.
* Remember that :doc:`directly-executed jobs <policies>` are monitored and may
  be terminated without warning, whoever (or whatever) started them.


Keep the agent in check
-----------------------

Approve commands, don't wave them through
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Most agents can run in a mode where they execute commands without asking.
**Do not use this mode on Prospero.** Read each command before approving it,
and be especially wary of commands that:

* delete or overwrite files (``rm -rf``, ``mv``, ``>``, ``rsync --delete``);
* change permissions (``chmod``, ``chgrp``, ``setfacl``), particularly on
  shared project directories in ``/mnt/scratch/projects``;
* submit or cancel jobs (``sbatch``, ``scancel``);
* install software or download files from the internet;
* open network connections, tunnels or listening ports;
* touch anything in ``~/.ssh`` or other credential files.

Many tools allow you to set up an *allow list* and *deny list* of commands.
Use them: it is far safer to allow a few read-only commands (``ls``, ``cat``,
``squeue``, ``sacct``, ``git status``) than to allow everything.

Job submission
^^^^^^^^^^^^^^

Agents can write and submit job scripts very quickly, which makes it easy to
submit a lot of poorly sized work by accident.

* Read the ``#SBATCH`` lines of every script before it is submitted. Request
  what you need, and no more (see :doc:`slurm-requesting-resources` and
  :doc:`slurm-best-practice`).
* Do not let an agent submit jobs in a loop (for example, "submit, wait, read
  the error, fix, resubmit") without supervision. A small mistake can turn
  into hundreds of failed jobs.
* Use the ``test`` partition for trial runs, and move to ``nodes`` or ``long``
  only once a job works.
* Prefer :doc:`job arrays <slurm-job-arrays>` to many separate submissions.
* Unless otherwise arranged with ITS, GPU users can use a maximum of 2 GPUs at
  once (see :ref:`slurm-prospero-partitions`). This applies to jobs submitted
  by agents too.
* Be aware that Prospero is a :ref:`heterogeneous facility
  <slurm-heterogeneous-nodes>`. Agents trained on generic examples will not
  know this, so check that scripts follow the guidance for Prospero.

Give the agent the local rules
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Most agents read a project instruction file (such as ``AGENTS.md``,
``CLAUDE.md`` or ``.github/copilot-instructions.md``) at the start of each
session. Adding a short description of Prospero's rules makes it much less
likely that the agent will do something it shouldn't. A starting point:

.. code-block:: markdown

   # Working on Prospero (LJMU HPC)

   - This is a shared HPC cluster. Never run builds, tests, data processing
     or model inference on the login node. Use SLURM (sbatch or srun).
   - Never submit or cancel jobs without asking me first. Show me the full
     job script before any sbatch command.
   - Use the `test` partition for trial runs. Request only the cores, memory
     and time that the job needs.
   - Prospero is heterogeneous: follow the project's existing job scripts
     rather than writing generic ones.
   - Working data lives in /mnt/scratch/users/<username>, which is NOT backed
     up. Do not write large files to the home directory.
   - Never read, print or modify anything in ~/.ssh, or any file containing
     passwords, tokens or API keys.
   - Never delete files, change permissions, install software or open network
     ports without asking me first.

An instruction file helps, but it is not a guarantee. Agents do not always
follow instructions, so keep approving commands yourself.


Data, privacy and confidentiality
---------------------------------

Most agents send the content of the files they read, and the output of the
commands they run, to a cloud service for processing. Before using an agent,
think about what it can see.

* Prospero's :doc:`conditions of use <policies>` already prohibit storing
  personal data and survey data on the system. Do not use an agent to process
  such data anywhere else either, unless it has been explicitly approved for
  that purpose.
* Do not let an agent read **confidential or commercially sensitive data**,
  **data provided under a licence or data sharing agreement** that does not
  permit it, or **unpublished data belonging to collaborators** without their
  agreement.
* Check the terms of your agent's service: whether your data may be used to
  train models, where it is processed, and how long it is kept. Where LJMU
  provides or recommends particular AI tools, prefer those.
* Start the agent in the directory of the project you are working on, not in
  your home directory or a shared project area, so that it cannot wander into
  unrelated files.

Credentials and secrets
^^^^^^^^^^^^^^^^^^^^^^^

* **Never** let an agent read your SSH private keys, your ``~/.ssh``
  directory, or your LJMU password.
* If an agent needs an API key, keep it out of your code and out of Git.
  Store it in a file that only you can read (``chmod 600``), and never in a
  shared directory or a job script that others can see.
* If you think a key or password has been exposed, revoke or change it
  immediately and, for LJMU credentials, raise a ticket on the
  `LJMU Helpdesk <https://helpme.ljmu.ac.uk/#dashboard>`_.


Security
--------

* Agents must not be used to circumvent Prospero's security features, for
  example by opening tunnels, running services on open ports, or using
  someone else's account or files.
* Be alert to **prompt injection**: text in a file, web page, README or
  dataset that is written to manipulate an AI agent into doing something
  else. Treat instructions that appear in data with extreme suspicion, and do not let
  an agent act on them. If in doubt, contact ITS via the Helpdesk (see :doc:`help`).
* Be cautious when an agent suggests installing packages. Check the package
  name carefully (agents sometimes invent plausible-sounding package names,
  which attackers can register). Prefer software provided via
  :doc:`modules <slurm-using-modules>` or a :doc:`conda environment
  <modules-anaconda>` that you control. System-wide software can be requested
  via the Helpdesk (see :doc:`help`).


Running AI models on Prospero's GPUs
------------------------------------

Some users run open-weight language models on Prospero itself, for example to
keep data on campus. If you do:

* Run models only inside jobs on the ``gpu-a100`` or ``gpu-h200`` partitions,
  **never on the login node**.
* Do not leave inference servers running when you are not using them. A GPU
  that is reserved but idle is unavailable to everyone else. Set a sensible
  ``--time`` and cancel the job when you have finished.
* Model weights are large. Store them in ``/mnt/scratch/users/<username>``
  rather than your home directory, and point download caches there (for
  example, set ``HF_HOME`` for Hugging Face tools). Share a single copy within
  a research group in ``/mnt/scratch/projects`` rather than each person
  downloading their own. See :doc:`data-storage`.
* Check that the model's licence permits your intended use.


Research integrity
------------------

* **Check the agent's work.** Agents can produce code that runs but gives the
  wrong answer, quietly change parameters, or "fix" a failing test by
  weakening it. Review changes before you rely on them, and test against known
  results.
* **Keep a record.** Use Git so that every change the agent makes can be seen
  and reversed. Note which tools you used, and for what, in your research
  records.
* **Follow the rules on disclosure.** Many journals, funders and examiners
  require you to declare how AI tools were used. Follow their policies and
  LJMU's guidance on the use of AI in research and assessment.


Quick checklist
---------------

Before starting an agent session on Prospero, check that:

* the agent is set to ask before running commands;
* you have started it in the right project directory, ideally inside an
  interactive job;
* it cannot see personal, confidential or licensed data, or your credentials;
* your project instruction file describes Prospero's rules;
* you will review every job script before it is submitted;
* any changes it makes are tracked in Git.

If you are unsure whether something is allowed, please ask via the
`LJMU Helpdesk <https://helpme.ljmu.ac.uk/#dashboard>`_ before you start.
