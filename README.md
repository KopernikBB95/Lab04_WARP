# Continous Integration Practice Project
Hello Word Program used to practice continous integration.

#### Workflow triggers:
- Manual run `(workflow_dispatch)`
- Pull request to `main` branch (`pull_request`)
- Push to `main` branch (`push`)

#### Controls:
- Repository structure check - check if project path was provided, check if program exists in path folder, `readme.md` present and has content(`Check repository structure`)
- Restore - reads the project and downloads required packages, selects correct shell, and reads the project path safely with spaces (`Restore dependencies`)
- Build - builds project with release configuration and skips restore (`Build project`)
- Run - runs the project without building it again and shows the output (`Run project`)
- Publish — publishes the project in Release configuration without restoring dependencies again into `./artifacts/app` (`Publish project`)