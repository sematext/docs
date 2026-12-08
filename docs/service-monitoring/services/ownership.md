title: Service Ownership
description: Record who owns each service and where its code lives

Service ownership records the people responsible for each service and the repository that holds its code, and shows them wherever the service appears.

## Ownership screen

**Service Monitoring → Services → Ownership** lists all services with their owners and repository:

| Column | Meaning |
|---|---|
| **Service** | The service name. Click the row to open the service's **Owners & repo** tab. |
| **Environment** | **Kubernetes** or **Bare-Metal**. |
| **Namespace / Host** | Where the service runs. |
| **Owners** | The service's owners, or **+ Add owner**. |
| **Repository** | The repository URL, if set. |

Search by service or owner name to find the services a person owns, or the services nobody owns yet. The **Kubernetes** and **Bare-Metal** chips and **Show idle services** work as on [All Services](index.md#filter-the-list).

![Ownership screen listing services with their owners and repositories](../../images/service-monitoring/services/ownership.png)

## Owners

Owners are users of your Sematext account who have access to the service's Infra App. Pending invitees can be added too, and are shown as invitation pending. Owners are people, not free-text team names. If you don't see an owner of a service among the list of users you can invite them to Sematext. Once they join you will be able to set them as service owners.

Owners appear in the service page header, on the **Owners & repo** tab, and on the Ownership screen. They don't change who receives alert notifications: configure [notification recipients](/docs/alerts/) on the alert rules for that.

## Repository

Each service can have one repository URL, starting with `http://` or `https://`. Point it at the repository, or at the folder within a repository that holds the service. When the repository is on GitHub, [Deployment Analysis](deployments.md#deployment-analysis) links to it as it was at the deployed commit. You can point to private repositories. Sematext doesn't look at the repo itself, it just uses the repo URL to link to it. This is handy on when investigating a service regression after a deployment. When the service's repo is specified and deployment events carry deployment details, Sematext can link to a specific release and such.

## Who can make changes

Account owners and admins who are also owners or admins of the service's Infra App can add and remove owners and set the repository. Other users can see them but not change them.
