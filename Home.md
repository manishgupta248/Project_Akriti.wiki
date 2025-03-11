## Welcome to the Project_Akriti 

Since you're new to CI/CD tools, have a GitHub account, and have already pushed your Django-Next.js project to a GitHub repository via VS Code, I’ll guide you step-by-step to set up GitHub Actions for automated testing (no deployment for now). GitHub Actions is a great choice because you’re already using GitHub, it’s beginner-friendly, and it integrates seamlessly with your existing repository. We’ll focus solely on testing your backend (Django) and frontend (Next.js) whenever you push code changes, and I’ll explain everything slowly and clearly.

What We’ll Do
Set up a GitHub Actions workflow to:
Run backend tests (Django with pytest).
Run frontend tests (Next.js with jest).
Skip deployment for now, focusing only on testing.
Use your existing project in VS Code.

Prerequisites
Your Project: Already in a GitHub repository (e.g., username/django-next-boilerplate).
VS Code: You’re editing your project here and pushing via Git.
Assumptions:
Backend: Django with requirements.txt.
Frontend: Next.js with package.json.
No tests exist yet—we’ll add basic ones.


Step 1: Understand GitHub Actions Basics
What is it?: GitHub Actions is a tool that runs automated tasks (like testing) whenever something happens in your repository (e.g., pushing code).
Where does it live?: In a file inside .github/workflows/ in your repository.
How does it work?: It runs jobs (e.g., “test backend”) on virtual machines provided by GitHub.
We’ll create a simple workflow to test your code whenever you push changes.


Step 2: Prepare Your Project for Testing
Before setting up GitHub Actions, let’s ensure your project has basic testing tools.

Backend (Django)
Open VS Code:
Open your project folder (e.g., Django-Next BoilerPlate).
Check requirements.txt:
Open requirements.txt in the root or backend folder.

















