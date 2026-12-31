# Kukkapalli Yeswanth

**Java backend · Cloud & DevOps**

I’m a computer science engineering student looking for Java backend and cloud engineering roles. I build REST APIs with Spring Boot and MySQL, package applications with Docker and Helm, and test changes with GitHub Actions.

[**Explore my portfolio**](https://yeswanth-java-cloud.tonedmetal8192.chatgpt.site/) · Try the course API simulation and Helm example in your browser.

[Download résumé (PDF)](https://yeswanth-java-cloud.tonedmetal8192.chatgpt.site/Yeswanth-Resume.pdf) · [Email](mailto:yaswanth01252006@gmail.com) · [LinkedIn](https://www.linkedin.com/in/kukkapalli-yeswanth-677308367/)

## Selected projects

| Project | What to review |
| --- | --- |
| [Spring Boot course API](https://github.com/Yeswant0106/java-fullstack-development) | [Two service tests](https://github.com/Yeswant0106/java-fullstack-development/blob/main/Skill-07-RestAPI/src/test/java/com/klu/restapi/service/CourseServiceTest.java) check that updates preserve the course ID and never create a missing record. |
| [Kubernetes deployments with Helm](https://github.com/Yeswant0106/kubernetes-helm-deployment) | The [Deployment template](https://github.com/Yeswant0106/kubernetes-helm-deployment/blob/main/Lab-07-CICD-with-Helm-Deploy/cicd-app/templates/deployment.yaml) omits the replica count when autoscaling is enabled. |
| [Docker and Apache](https://github.com/Yeswant0106/docker-apache-webserver) | [Follow the CI run](https://github.com/Yeswant0106/docker-apache-webserver/actions) from image build to HTTP checks for valid and missing pages. |
| [Azure recovery plan](https://github.com/Yeswant0106/azure-disaster-recovery) | Review the SpendWise failover procedure alongside the architecture slides. |
| [Invoice API](https://github.com/Yeswant0106/springboot-invoice-api) | Review how Spring Boot stores and lists invoices in MySQL. |
| [Transport API](https://github.com/Yeswant0106/springboot-transport-api) | Follow a transport record from the POST endpoint to MySQL. |

## Inside the course API

```mermaid
flowchart LR
  A["PUT /courses/{id}"] --> B[CourseController] --> C[CourseService]
  C --> D{Course exists?}
  D -->|Yes| E[Save with same ID] --> F[200 OK]
  D -->|No| G[404 Not Found]
```

[Read the Spring Boot implementation](https://github.com/Yeswant0106/java-fullstack-development/tree/main/Skill-07-RestAPI) · [Browse all repositories](https://github.com/Yeswant0106?tab=repositories)

[![Profile links](https://github.com/Yeswant0106/Yeswant0106/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Yeswant0106/Yeswant0106/actions/workflows/ci.yml)
