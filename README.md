"# employee-portal" 
"Login Feature Added" 


GitHub is a cloud-based platform used to:

Store code online, Manage source code using Git, Collaborate with other developers Track changes, issues, and improvements

We use GitHub to:

Back up code securely, Work as a team on the same project, Review code before merging, Maintain project history, Share projects publicly (portfolio)

Project Management:

Boards, Tasks, Progress tracking

CI/CD Integration:

GitHub integrates with:

GitHub Actions, Jenkins, AWS, Docker, Kubernetes

Example:

Code push → Build → Test → Deploy



simple example for GitHub actions is:

Developer writes code
↓
Git tracks changes
↓
Code pushed to GitHub
↓
Pull Request created
↓
Code reviewed
↓
Merged to main
↓
Deployed to production

REPOSITORIES:

creating the repository click new repository in GitHub dashboard and give example as "employee-portal" and keep visibility as public and click create so the repository will be created now run the below command in cmd prompt for the new repository

echo "# employee-portal" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/lakshmivyshnavithota/employee-portal.git
git push -u origin main
(…or push an existing repository from the command line
git remote add origin https://github.com/lakshmivyshnavithota/employee-portal.git
git branch -M main
git push -u origin main)

Cloning:

for cloning the git repo we use command as git clone (give the repo link here)

so the repo will be clone to our existing code

Forking Repositories:

For forking the repositories we don't have the access but example we can give it as if we have 
ex: Original repo: company/employee-portal

steps to fork: click fork in repo and give the repo as lakshmivyshnavithota/employee-portal

Deleting the repo:

for deleting the repo go to repo settings and scroll to danger zone and click on deleting the repo and give the project name as "employe-portal" and click delete it will delete the repo

Branching and merging:

For branching take a new example as feature-login and run the commands in cmd prompt as below

git checkout -b feature-login
echo "Login Feature Added" >> README.md
git add README.md
git commit -m "Added login feature"

Now the branching is done now we need to merge it to main branch by using the below commands as

git checkout main
git merge feature-login


PULL REQUEST:

Click New Pull Request

Base: main

Compare: feature-login

Add description:

Added login feature for employees

Create PR

Reviewer approves

Merge PR
