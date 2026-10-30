Welcome to the namespacerequestflow wiki!

Namespace Request Flow. The first one covered agent readiness; this one covers the other half of the role, provisioning infrastructure against policy. It walks a request from start to finish:

Request: choose whether an AI agent asks on your behalf or you ask directly. Then pick the team, environment, CPU and memory.
Policy checks: these update live as you change the form. It opens with the cost center empty, so the first check fails and the button is blocked, just like the agent story in your guide. Type CC-40217 and it turns green. Try 32 CPUs in staging, or too much memory per CPU, to trip other rules.
Generated change: shows the infrastructure file (YAML) that will be added to Git, with its exact folder path, and records whether an agent or a person requested it.
Pull request and deploy: opens a simulated pull request. Three automated checks run and pass, then the review rules apply:
dev or staging can merge as soon as the checks pass.
prod needs a team lead’s approval first.
After you merge, a timeline shows Argo CD picking up the change and the namespace coming up healthy.
