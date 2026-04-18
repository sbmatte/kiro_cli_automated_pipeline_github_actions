================================================================
  GitHub Actions Pipeline Generator — Complete Guide
================================================================

FILES IN THIS FOLDER
--------------------
  github-actions-generator.html  → The UI tool (open in browser)
  README.txt                     → This guide


================================================================
  STEP 1: HOW TO OPEN THE UI
================================================================

Option A (Terminal):
  xdg-open /home/sumit/Documents/automated_pipeline/github-actions-generator.html

Option B (File Manager):
  Open Files → Navigate to Documents/automated_pipeline
  Double-click github-actions-generator.html

It opens in your browser. No internet or server needed.


================================================================
  STEP 2: HOW TO USE THE UI
================================================================

1. Enter your project/repo name in the text box
   (e.g., "my-web-app")

2. Check one or more project types:
   Python, Django, Node.js, React, Java (Maven/Gradle),
   .NET, Go, Rust, Docker

3. Toggle pipeline options as needed:
   - Linting     → checks code style/errors
   - Tests       → runs your test suite
   - Coverage    → generates code coverage report
   - Deploy      → adds a deploy/build step
   - Caching     → speeds up installs between runs
   - Version Matrix → tests across multiple language versions

4. Click "Generate Pipeline YAML"
   → YAML appears in the preview box below

5. Click "Download .yml"
   → Saves as <project-name>-ci.yml to your Downloads folder


================================================================
  STEP 3: HOW TO USE THE YAML IN GITHUB ACTIONS
================================================================

1. Create a GitHub repository (if you don't have one):
   https://github.com/new

2. In your project folder, create this directory structure:
     your-project/
     └── .github/
         └── workflows/
             └── your-pipeline.yml   ← paste/move the downloaded file here

3. Commit and push:
     git add .github/workflows/your-pipeline.yml
     git commit -m "Add CI pipeline"
     git push origin main

4. Go to your GitHub repo → click the "Actions" tab
   → You will see your pipeline running automatically!

The pipeline triggers on every push or pull request to main/master.


================================================================
  STEP 4: WHAT DOES THE GENERATED YAML DO?
================================================================

The YAML file defines an automated workflow that GitHub runs
on their servers every time you push code. Here's what happens:

  PUSH CODE → GitHub detects it → Spins up a virtual machine
  → Checks out your code → Installs dependencies
  → Runs lint (if selected) → Runs tests (if selected)
  → Reports results (pass/fail) → Notifies you

Per project type:
  Python/Django  → Sets up Python, installs pip packages, runs pytest
  Node.js/React  → Sets up Node, runs npm ci, runs npm test, builds app
  Java (Maven)   → Sets up JDK, runs mvn verify
  Java (Gradle)  → Sets up JDK, runs ./gradlew build test
  .NET           → Sets up dotnet SDK, runs dotnet test
  Go             → Sets up Go, runs go build + go test
  Rust           → Installs Rust toolchain, runs cargo test
  Docker         → Builds Docker image, pushes to Docker Hub on main branch

If you selected "Deploy" for React → it auto-deploys to GitHub Pages.
If you selected "Docker" → it pushes your image to Docker Hub
  (requires DOCKER_USERNAME and DOCKER_PASSWORD secrets — see Step 6).


================================================================
  STEP 5: GITHUB-HOSTED RUNNERS (Default, Free)
================================================================

GitHub provides free virtual machines (runners) automatically.
You don't need to do anything — the YAML already uses:
  runs-on: ubuntu-latest

Free tier limits (public repos): Unlimited
Free tier limits (private repos): 2,000 minutes/month

No setup needed. Just push your code and it runs.


================================================================
  STEP 6: SELF-HOSTED RUNNERS (Your Own Machine/Server)
================================================================

Use this if you want to run pipelines on your own machine
(faster, free, or needs local resources).

--- Setup on your machine ---

1. Go to your GitHub repo
   → Settings → Actions → Runners → "New self-hosted runner"

2. Select your OS (Linux/macOS/Windows)
   GitHub will show you commands like:

     mkdir actions-runner && cd actions-runner
     curl -o actions-runner-linux-x64-2.x.x.tar.gz -L https://github.com/...
     tar xzf ./actions-runner-linux-x64-2.x.x.tar.gz
     ./config.sh --url https://github.com/YOUR_USER/YOUR_REPO --token YOUR_TOKEN
     ./run.sh

3. To use your self-hosted runner, change the YAML line:
     runs-on: ubuntu-latest
   to:
     runs-on: self-hosted

4. To run as a background service (so it survives reboots):
     sudo ./svc.sh install
     sudo ./svc.sh start

Your machine will now pick up and run jobs from GitHub.


================================================================
  STEP 7: ADDING SECRETS (for Docker, Deploy, etc.)
================================================================

Some pipelines need secrets (passwords, tokens). Never put
these in your YAML file. Use GitHub Secrets instead:

1. Go to your repo → Settings → Secrets and variables → Actions
2. Click "New repository secret"
3. Add these based on what you selected:

   For Docker pipeline:
     Name: DOCKER_USERNAME   Value: your Docker Hub username
     Name: DOCKER_PASSWORD   Value: your Docker Hub password/token

   For deployment to cloud:
     Name: AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY (for AWS)
     Name: HEROKU_API_KEY (for Heroku)

The YAML references them as: ${{ secrets.SECRET_NAME }}


================================================================
  STEP 8: CAN THE PIPELINE DEPLOY A WEBSITE?
================================================================

YES — here's what each pipeline can do for websites:

  React (with Deploy option checked):
    → Automatically deploys to GitHub Pages after every push to main
    → Your site will be live at: https://YOUR_USERNAME.github.io/REPO_NAME
    → Enable GitHub Pages: repo Settings → Pages → Source: gh-pages branch

  Node.js:
    → Builds your app. Add a deploy step to push to:
       Heroku, Vercel, Netlify, AWS, Railway, Render, etc.

  Docker:
    → Builds and pushes your Docker image to Docker Hub
    → You can then pull and run it on any server/VPS
    → Or connect Docker Hub to services like Render/Railway for auto-deploy

  Django/Python:
    → Add a deploy step to push to Heroku or AWS Elastic Beanstalk

SUMMARY: The pipeline itself runs in the cloud (GitHub's servers).
It can BUILD and DEPLOY your website automatically. Your website
then runs on whatever hosting platform you deploy to.


================================================================
  STEP 9: QUICK EXAMPLE END-TO-END (React App)
================================================================

1. Create React app:
     npx create-react-app my-app && cd my-app

2. Init git and push to GitHub:
     git init
     git remote add origin https://github.com/YOU/my-app.git
     git push -u origin main

3. Open the generator UI, enter "my-app", check React + Deploy + Tests
   Download the YAML

4. Place YAML:
     mkdir -p .github/workflows
     mv ~/Downloads/my-app-ci.yml .github/workflows/ci.yml

5. Push:
     git add . && git commit -m "Add CI" && git push

6. GitHub Actions runs → tests pass → deploys to GitHub Pages
   Site is live at: https://YOU.github.io/my-app


================================================================
  NEED HELP?
================================================================

GitHub Actions docs:   https://docs.github.com/en/actions
Self-hosted runners:   https://docs.github.com/en/actions/hosting-your-own-runners
GitHub Pages:          https://docs.github.com/en/pages
Docker Hub:            https://hub.docker.com

================================================================


 ## Pipeline Options are toggles that control what extra steps get added inside the generated YAML jobs (when using checkboxes).

  ┌───────────────────────┬──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
  │ Option                │ What it adds to the YAML                                                                                             │
  ├───────────────────────┼──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ 🔍 **Linting**        │ A step that checks your code for style errors/bad syntax (flake8 for Python, ESLint for Node, Clippy for Rust, etc.) │
  │ ✅ **Tests**          │ A step that runs your test suite (pytest, npm test, mvn verify, go test, etc.)                                        │
  │ 📊 **Coverage**       │ Runs tests with coverage measurement and uploads the report to Codecov                                               │
  │ 🚀 **Deploy Step**    │ Adds a build/deploy step — e.g. `npm run build` for Node, GitHub Pages deploy for React                               │
  │ ⚡ **Caching**        │ Caches downloaded packages (pip, npm, maven, etc.) so subsequent runs are faster                                      │
  │ 🔢 **Version Matrix** │ Runs the pipeline multiple times across multiple language versions (e.g. Python 3.10, 3.11, 3.12 all in parallel)     │
  └───────────────────────┴──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
## These only apply to checkbox-selected jobs. If you use the description textbox, the parser picks up these things automatically from your text (e.g. writing "with pytest and coverage" will include both test and coverage steps).
