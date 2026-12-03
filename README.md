# Continuous Integration Practice Project
[![Build](https://github.com/KopernikBB95/Lab04_WARP/actions/workflows/build.yml/badge.svg)](https://github.com/KopernikBB95/Lab04_WARP/actions/workflows/build.yml)

Hello World Program used to practice continuous integration.

## Target program
Checks Lab04.csproj after every trigger listed below.
Lab04.csproj is a .NET 10.0.x console application. 

## Workflow triggers:
- Manual run `(workflow_dispatch)`
- Pull request to `main` branch (`pull_request`)
- Push to `main` branch (`push`)

## Controls:
- Repository structure check - check if project path was provided, check if program exists in path folder, `README.md` present and has content (`Check repository structure`)
- Restore - reads the project and downloads required packages, selects correct shell, and reads the project path safely with spaces (`Restore dependencies`)
- Build - builds project with release configuration and skips restore (`Build project`)
- Run - runs the project without building it again and shows the output (`Run project`)
- Publish — publishes the project in Release configuration without restoring dependencies again into `./artifacts/app` (`Publish project`)
- Upload artifact - uploads `./artifacts/app` as an artifact with commit SHA, keeps it for 7 days (`Upload build artifact`)

## Logs and artifacts
On the repository page, go to `Actions`. Find the workflow run you want to check and click on it (usually named as respective commit). At the bottom of the page there is `Artifacts` window. Logs can be accessed by clicking on action name on the left under `All jobs`. 

