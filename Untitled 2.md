How does terraform help with the devops workflow. The cicd pipeline. Continous integration, deployment etc

By different environments, we are talking about staging, testing, prod etc — can keep everything stable and mirrored, so we can get consistent results

DRY - Don’t repeat yourself

To go with DRY, use variables and resources so you don’t repeat yourself

When setting up different environments we can sue variables and we can have if statements. If we are in prod do x, if we are in testing do y. Like machine size etc or use terraform workspaces