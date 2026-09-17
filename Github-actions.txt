
The easiest way to understand GitHub Actions is to think of it as:

“When X happens in my GitHub repository, run these commands on a computer.”

A GitHub Actions workflow is just a YAML file that describes when to run something and what to run.

Here’s the mental model:

Repository event
      ↓
   Workflow
      ↓
     Jobs
      ↓
    Steps
      ↓
Commands / Marketplace Actions

1. Workflow files: .github/workflows/

GitHub looks for workflow files inside:

.github/
└── workflows/
    └── ci.yml


For example:

name: CI

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20

      - run: npm install

      - run: npm test


Don't worry about understanding every line yet. We're going to break it apart.

2. name: Give your workflow a name
name: CI


This is simply the human-readable name of the workflow.

You'll see it in GitHub's Actions tab.

It has no effect on what actually happens.

You could write:

name: My Awesome Workflow


or:

name: Build and Test

3. on: When should the workflow run?

This is one of the most important concepts.

on:
  push:


means:

"Run this workflow whenever someone pushes commits to the repository."

For example, you might have:

on:
  push:


Now:

git add .
git commit -m "Fix login bug"
git push


causes GitHub to start your workflow.

Restricting it to a branch

You can say:

on:
  push:
    branches:
      - main


Now the workflow runs when something is pushed to main.

A push to:

feature/login


wouldn't trigger this workflow.

You can also write the common shorthand:

on:
  push:
    branches: [main]


Same basic idea.

4. Triggers aren't limited to push

GitHub Actions supports many events.

For example:

on:
  pull_request:


means:

Run when a pull request is created/updated.

Or:

on:
  workflow_dispatch:


means:

Allow me to manually start this workflow from GitHub.

You can combine events:

on:
  push:
    branches: [main]

  pull_request:
    branches: [main]

  workflow_dispatch:


So your logic becomes:

Push to main ────────┐
                     │
Pull request → main ─┼──→ Run workflow
                     │
Manual trigger ──────┘


This is the first major piece of the mental model:

on determines when the automation starts.

5. jobs: What work should GitHub perform?

After deciding when to run, you need to tell GitHub what to do.

That's where jobs comes in.

jobs:
  test:


test is the ID of your job.

You could call it:

jobs:
  test:


or:

jobs:
  build:


or:

jobs:
  deploy:


The name is yours to choose.

A workflow can have multiple jobs:

jobs:
  test:
    ...

  build:
    ...

  deploy:
    ...


Think:

Workflow
│
├── test job
├── build job
└── deploy job

6. runs-on: Where does the job run?

A job needs a computer.

For example:

jobs:
  test:
    runs-on: ubuntu-latest


You're essentially saying:

"GitHub, give this job a fresh Ubuntu machine."

GitHub provides a runner for the job.

Common choices include:

runs-on: ubuntu-latest


or:

runs-on: windows-latest


or:

runs-on: macos-latest


For most Node.js projects, you'll commonly see:

runs-on: ubuntu-latest


So now we have:

When?
  ↓
push to main

What?
  ↓
test job

Where?
  ↓
Ubuntu machine

7. steps: What should happen inside the job?

Now we get to the actual work.

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - ...
      - ...
      - ...


A job consists of steps.

For example:

steps:
  - run: npm install
  - run: npm test


The runner essentially does:

Start Ubuntu machine
        ↓
Run npm install
        ↓
Run npm test
        ↓
Finish


By default, steps execute in order.

That's important.

If you have:

steps:
  - run: echo "Step 1"
  - run: echo "Step 2"
  - run: echo "Step 3"


you get:

Step 1
Step 2
Step 3

8. run: Execute a shell command

This:

- run: npm test


means:

Execute npm test on the runner.

You can run basically whatever commands your environment supports:

- run: npm install
- run: npm test
- run: npm run build


You can even use multiple commands:

- run: |
    npm install
    npm test
    npm run build


The | means the YAML value continues onto multiple lines.

So run is essentially:

"Type this command into the terminal."

9. But where did our source code come from?

Here's a subtle but extremely important point.

When GitHub gives you a runner, it's basically a fresh machine.

Your repository isn't automatically sitting there as normal files.

That's why you'll frequently see:

- uses: actions/checkout@v4


This is an Action.

It tells GitHub to use the official checkout action, which checks your repository's code out onto the runner.

Think of it as:

Fresh Ubuntu machine
        ↓
actions/checkout
        ↓
Your repository files
        ↓
npm install
        ↓
npm test


Without checkout, commands such as:

npm install


may have no project files to work with.

10. What is uses:?

This is the other major thing you'll see in steps.

You have:

- run: npm test


and:

- uses: actions/checkout@v4


They're both steps, but they're doing different things.

run
- run: npm test


means:

Run a command myself.

uses
- uses: actions/checkout@v4


means:

Use an existing GitHub Action that somebody has packaged for me.

This is where the GitHub Marketplace becomes useful.

11. Marketplace Actions

Imagine you need to set up Node.js.

You could manually download Node.js, configure paths, etc.

But someone has already created an Action for this:

- uses: actions/setup-node@v4


This is GitHub's official setup-node action.

You can configure it:

- uses: actions/setup-node@v4
  with:
    node-version: 20


The with section provides configuration to the action.

Conceptually:

setup-node action
       ↑
       │
node-version: 20


You're saying:

"Use the setup-node Action, and configure it to install/use Node.js 20."

12. Why use Actions instead of writing everything ourselves?

Suppose you didn't have setup-node.

You'd need to figure out:

Where do I download Node?
How do I install it?
How do I configure PATH?
How do I handle different OS versions?
How do I cache dependencies?
How do I handle versions?


An Action packages that logic for you.

So instead of:

- run: [a bunch of complicated setup commands]


you can do:

- uses: actions/setup-node@v4
  with:
    node-version: 20


This is one of the biggest benefits of GitHub Actions:

You can compose reusable automation instead of reinventing common setup logic.

13. Putting it all together

Here's a realistic Node.js CI workflow:

name: Node CI

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20

      - name: Install dependencies
        run: npm install

      - name: Run tests
        run: npm test


Let's read this like English:

Workflow: Node CI

When: Someone pushes to main

Job: Run a job called test

Machine: Ubuntu

Step 1: Get my repository's code

Step 2: Set up Node.js 20

Step 3: Install my dependencies

Step 4: Run my tests

That's essentially all GitHub Actions is doing here.

14. The complete hierarchy

It's useful to memorize this structure:

name: My Workflow

on:
  push:
    branches: [main]

jobs:

  test:
    runs-on: ubuntu-latest

    steps:

      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20

      - run: npm install

      - run: npm test


Visually:

WORKFLOW
│
├── name
│
├── on
│   └── push
│       └── main
│
└── jobs
    │
    └── test
        │
        ├── runs-on
        │   └── ubuntu-latest
        │
        └── steps
            │
            ├── checkout
            ├── setup Node
            ├── npm install
            └── npm test


If you understand this hierarchy, you've got the foundation.

15. Multiple jobs

Here's where Actions gets more interesting.

You might have:

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4
      - run: npm install
      - run: npm test

  lint:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4
      - run: npm install
      - run: npm run lint


Now you have:

             Workflow
                 │
        ┌────────┴────────┐
        ↓                 ↓
      test               lint
        │                 │
   Ubuntu runner     Ubuntu runner
        │                 │
    npm test         npm run lint


By default, independent jobs can run in parallel.

That's useful because testing and linting don't necessarily need to wait for each other.

16. Jobs can depend on other jobs

Suppose you want:

test
 ↓
build
 ↓
deploy


You can express that with needs:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - run: npm test

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - run: npm run build

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - run: ./deploy.sh


The logic is:

test
  │
  │ succeeds
  ↓
build
  │
  │ succeeds
  ↓
deploy


If test fails, build won't run normally.

This lets you construct fairly sophisticated pipelines.

17. Actions vs commands

This distinction is worth drilling into.

Commands
- run: npm test


You are telling the runner:

"Execute this shell command."

Actions
- uses: actions/setup-node@v4


You're telling GitHub:

"Run this reusable piece of automation."

So a workflow often looks like:

Reusable Action
      ↓
Reusable Action
      ↓
Your command
      ↓
Your command


For example:

steps:
  - uses: actions/checkout@v4
  - uses: actions/setup-node@v4
    with:
      node-version: 20
  - run: npm install
  - run: npm test


The first two steps use reusable Actions.

The last two execute your project's commands.

18. Why @v4?

You'll often see:

actions/checkout@v4
actions/setup-node@v4


The @v4 specifies the version/ref of the Action you're using.

Think roughly:

actions/setup-node
        │
        └── @v4


means:

Use version 4 of this Action.

You'll also encounter tags or commit SHAs when pinning Actions more strictly.

For a beginner, the important thing is simply:

Don't randomly change the @v4; it identifies the version of the reusable Action you're asking GitHub to run.

19. A very important detail: each job gets its own runner

Consider:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - run: echo "hello"

  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "world"


Don't imagine one permanent computer.

Think:

test job
   ↓
fresh runner
   ↓
job finishes
   ↓
runner goes away


build job
   ↓
another runner
   ↓
job finishes


This explains why you frequently need:

- uses: actions/checkout@v4


in each job that needs repository files.

It also explains why sharing files between jobs requires mechanisms such as artifacts.

20. The "CI" example

A very common beginner use case is Continuous Integration (CI).

Imagine your Node project:

my-project/
├── package.json
├── package-lock.json
├── src/
└── test/


You want GitHub to automatically test every push.

You create:

.github/workflows/ci.yml


with:

name: CI

on:
  push:
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20

      - run: npm ci
      - run: npm test


Now imagine you push code:

git push
   ↓
GitHub receives push
   ↓
"Does a workflow listen for push?"
   ↓
YES
   ↓
Start workflow
   ↓
Create Ubuntu runner
   ↓
Checkout repository
   ↓
Set up Node 20
   ↓
npm ci
   ↓
npm test
   ↓
SUCCESS ✅


If the tests fail:

npm test
   ↓
❌ exit code 1
   ↓
job fails
   ↓
GitHub reports failed workflow


That's the core logic behind CI.

21. One mental model I'd recommend

When looking at any GitHub Actions YAML, ask these questions in this order:

1. When?

Look at:

on:


Ask:

What event starts this?

2. What?

Look at:

jobs:


Ask:

What work is being performed?

3. Where?

Look at:

runs-on:


Ask:

What kind of runner is executing it?

4. How?

Look at:

steps:


Ask:

What happens, and in what order?

5. Reusable logic or my command?

Look at each step:

uses:


means reusable Action.

run:


means shell command.

That gives you a very reliable way to read workflows.

A final example, annotated
# Name shown in GitHub
name: Node CI

# WHEN should this run?
on:
  # Whenever code is pushed...
  push:
    # ...but only to main
    branches: [main]

# WHAT work should happen?
jobs:

  # A job called "test"
  test:

    # WHERE should it run?
    runs-on: ubuntu-latest

    # HOW should it work?
    steps:

      # Reusable Action:
      # put our repository files onto the runner
      - name: Checkout
        uses: actions/checkout@v4

      # Reusable Action:
      # configure Node.js
      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: 20

      # OUR command:
      # install project dependencies
      - name: Install
        run: npm ci

      # OUR command:
      # run the project's tests
      - name: Test
        run: npm test


If you can read that as:

When a push reaches main → create a test job on Ubuntu → checkout the code → install Node → install dependencies → run tests

then you've understood the fundamental logic of GitHub Actions.

One last thing: YAML indentation matters. Unlike many programming languages, YAML uses indentation to represent structure, so this:

jobs:
  test:
    runs-on: ubuntu-latest


is structurally different from incorrectly indenting runs-on. When you're learning, treat the indentation as part of the syntax, not merely formatting.


GitHub Actions isn't a type of test.

GitHub Actions is an automation platform.

You can tell GitHub:

"Whenever someone pushes code, automatically install dependencies, run our tests, build the application, and tell us whether everything passed."

GitHub Actions performs those steps.