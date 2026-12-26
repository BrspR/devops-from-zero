# DevOps from Zero

A free DevOps course for beginners: 40 lessons in simple English, as 8 illustrated PDF books and as Markdown.

You need no DevOps experience. Lesson 1 begins with a baker and a shopkeeper, and explains why their shop has a problem. Lesson 4 runs your first app on Kubernetes. The last lessons cover how very large systems stay alive.

## The books

| Book | Lessons | Pages |
| :--- | :--- | ---: |
| [1. Start from Zero](books/Book-1-Start-from-Zero.pdf) | 1 to 4 | 158 |
| [2. Kubernetes](books/Book-2-Kubernetes.pdf) | 5 to 12 | 453 |
| [3. From Code to a Running Cluster](books/Book-3-From-Code-to-a-Running-Cluster.pdf) | 13 to 15 | 194 |
| [4. Daily Tools](books/Book-4-Daily-Tools.pdf) | 16 to 24 | 371 |
| [5. Terraform](books/Book-5-Terraform.pdf) | 25 to 27 | 142 |
| [6. Data Systems](books/Book-6-Data-Systems.pdf) | 28 to 31 | 222 |
| [7. Keeping Systems Reliable](books/Book-7-Keeping-Systems-Reliable.pdf) | 32 to 35 | 235 |
| [8. Going Further](books/Book-8-Going-Further.pdf) | 36 to 40 | 248 |

Do you prefer to read here on GitHub? Every lesson is also a Markdown file. See [all lessons](#all-lessons).

## How a lesson works

Every lesson has the same 12 sections. It starts with a small story from daily life and a list of new words. Then it explains the idea, shows when to use it, and lets you try it on your own laptop. At the end there are common mistakes, a cheat sheet, and exercises with answers.

- Parts called "Going deeper" are optional. Skip them on the first read.
- Commands are short, one step at a time, and you see what the result should look like.
- Most labs need only a laptop with Linux, macOS or WSL, and Docker.

**Where to start:** read Book 1 in order. After that, take the book you need. Lesson 1 has a small map that helps you choose.

## The books behind this course

This course is based on seven books, together with official documentation and practical experience. The explanations, stories, drawings and exercises here were newly written for beginners. The original books are not included.

| Book | Author | Edition |
| :--- | :--- | :--- |
| *The Kubernetes Book* | Nigel Poulton | |
| *Kubernetes: Up and Running* | Brendan Burns, Joe Beda, Kelsey Hightower | 2nd, O'Reilly, 2019 |
| *Terraform: Up and Running* | Yevgeniy Brikman | 3rd, O'Reilly, 2022 |
| *Fundamentals of DevOps and Software Delivery* | Yevgeniy Brikman | [Blog series, Gruntwork](https://www.gruntwork.io/books/fundamentals-of-devops) |
| *Designing Data-Intensive Applications* | Martin Kleppmann | 1st, O'Reilly, 2017 |
| *Release It!* | Michael T. Nygard | 2nd, Pragmatic Bookshelf, 2018 |
| *Site Reliability Engineering* | Betsy Beyer, Chris Jones, Jennifer Petoff, Niall Richard Murphy (editors) | 1st, O'Reilly, [free online](https://sre.google/sre-book/table-of-contents/) |

They are excellent, and they go deeper than this course. If a topic helps you, please buy or read the original. This project is not connected to these authors or publishers, and they have not endorsed it.

## All lessons

**Book 1: Start from Zero**

1. [What DevOps Is, and How Software Ships](lessons/0001-start-here-devops-and-how-software-ships.md)
2. [The Linux Terminal, YAML and Network Basics](lessons/0002-linux-terminal-yaml-and-network-basics.md)
3. [Containers and Docker from Zero](lessons/0003-containers-and-docker-from-zero.md)
4. [Your First Kubernetes App](lessons/0004-your-first-kubernetes-app.md)

**Book 2: Kubernetes**

5. [Kubernetes Architecture and the API](lessons/0005-k8s-architecture-and-control-plane-internals.md)
6. [Container Runtime, Images and Registry Mirrors](lessons/0006-container-runtime-images-and-registry-mirrors.md)
7. [Workload Controllers and the Pod Lifecycle](lessons/0007-workload-controllers-and-pod-lifecycle.md)
8. [Storage, CSI and Persistent Volumes](lessons/0008-storage-csi-and-persistent-volumes.md)
9. [Linux Networking, Services and CoreDNS](lessons/0009-service-networking-dns-and-traffic-routing.md)
10. [CNI, Ingress, Gateway API and Network Policies](lessons/0010-cni-ingress-network-policies-and-gateway-api.md)
11. [Configuration, Secrets, RBAC and Workload Security](lessons/0011-security-rbac-and-pod-security-standards.md)
12. [Scheduling, Resources and Autoscaling](lessons/0012-scheduling-resources-and-autoscaling.md)

**Book 3: From Code to a Running Cluster**

13. [CI/CD Pipelines from Zero](lessons/0013-ci-cd-pipelines-from-zero.md)
14. [Kustomize, Helm, GitOps and Observability](lessons/0014-gitops-helm-and-observability.md)
15. [Cluster Lifecycle, Stateful Apps and Disaster Recovery](lessons/0015-cluster-lifecycle-stateful-apps-and-disaster-recovery.md)

**Book 4: Daily Tools**

16. [grep: Find the One Line That Matters](lessons/0016-grep-the-full-book.md)
17. [curl: Ask a Server a Question](lessons/0017-curl-the-full-book.md)
18. [kubectl: Look Around in a Cluster](lessons/0018-kubectl-daily-inspection.md)
19. [kubectl: Find the Fault and Change Things Safely](lessons/0019-kubectl-debugging-and-changes.md)
20. [Docker and Docker Swarm: Look After Real Servers](lessons/0020-docker-and-swarm.md)
21. [git: From Zero to Safe Teamwork](lessons/0021-git-advanced-for-ops.md)
22. [Argo CD, Helm and Telepresence from the Terminal](lessons/0022-gitops-cli-helm-argocd-telepresence.md)
23. [psql, pg_dump and NATS: Ask the Data](lessons/0023-data-cli-psql-pgdump-nats.md)
24. [Write All Files for One Service](lessons/0024-writing-manifests-for-a-service-banking.md)

**Book 5: Terraform**

25. [Terraform First Steps and Infrastructure as Code](lessons/0025-terraform-first-steps-and-infrastructure-as-code.md)
26. [Terraform State, Modules and Environments](lessons/0026-terraform-state-modules-and-environments.md)
27. [Terraform Loops, Secrets, Testing and Teamwork](lessons/0027-terraform-loops-secrets-testing-and-teamwork.md)

**Book 6: Data Systems**

28. [How Databases Store and Describe Data](lessons/0028-how-databases-store-and-describe-data.md)
29. [Replication and Partitioning](lessons/0029-replication-and-partitioning.md)
30. [Transactions, Consistency and Consensus](lessons/0030-transactions-consistency-and-consensus.md)
31. [Batch and Stream Processing](lessons/0031-batch-and-stream-processing.md)

**Book 7: Keeping Systems Reliable**

32. [Stability Antipatterns and Patterns](lessons/0032-stability-antipatterns-and-patterns.md)
33. [Designing for Deployment, Versions and Capacity](lessons/0033-designing-for-deployment-versions-and-capacity.md)
34. [SRE, SLOs, Error Budgets and Monitoring](lessons/0034-sre-slos-error-budgets-and-monitoring.md)
35. [Incidents, On-Call, Postmortems and Chaos](lessons/0035-incidents-on-call-postmortems-and-chaos.md)

**Book 8: Going Further**

36. [Running Large Systems the Google Way](lessons/0036-running-large-systems-the-google-way.md)
37. [Secure Networks, Applications and Data](lessons/0037-secure-networks-applications-and-data.md)
38. [Architecture, Teams and Change](lessons/0038-architecture-teams-and-change.md)
39. [The Future of Data Systems](lessons/0039-the-future-of-data-systems.md)
40. [SRE Teams, Launches and Engagement](lessons/0040-sre-teams-launches-and-engagement.md)

Extra: [Docker Swarm Command Handbook](lessons/docker-swarm-command-handbook.md), a long reference for Lesson 20.

## Older versions

The Git history keeps every step of this project: three versions of the lessons (19, then 35, then 40) and five design samples of the first chapter. The samples are in [samples/](samples/). To see an older version of the lessons, open the [list of commits](https://github.com/BrspR/devops-from-zero/commits/main), choose one, and click "Browse files".

## Good to know

- **The example company is invented.** "Paloma", its services and its addresses are made-up names for the examples.
- **Tools change.** The text was written in December 2026. If a command behaves differently, check the official documentation.
- **Try things in a lab first.** Do not run a command on a real server before you understand it.
- **Found a mistake?** Please open an issue with the lesson number.

## License

© 2026 [BrspR](https://github.com/BrspR). Licensed under [CC BY-NC-SA 4.0](LICENSE).

You may share and change this course if you give credit, do not sell it, and share your version under the same license.
