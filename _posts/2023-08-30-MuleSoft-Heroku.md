---
layout: post
title: Heroku & MuleSoft POV
date: 2023-08-30 23:45:13 -0400
img: "posts/mule-heroku/mule-heroku.png"
description: Heroku and MuleSoft # Add post description (optional)
fig-caption: # Add figcaption (optional)
tags: [MuleSoft, Heroku, API]
---

Here I wanted to share my point of view on two cloud platforms that are often confused for their API capabilities MuleSoft and Heroku. For starters, let's set the context on these platforms. [MuleSoft](https://www.mulesoft.com) is a best-in-class Integration Platform as a Service (iPaaS) that offers a flexible way to build and manage APIs and Integrations, connecting systems. [Heroku](https://www.heroku.com/platform/runtime) is a Polyglot Cloud Platform for building modern applications in the cloud. The confusion comes from the fact that developers can build and run API on both platforms.

The number of customers I worked with confused the difference between an application or a Web API and Integrations. Often I hear customers say "I can build API on Heroku for my integrations". While this is true developers often build web or mobile applications and User Experience APIs for these apps hosted on Heroku. However, Heroku is NOT an Integration platform. Let's dive into this a bit deeper. 

Platform: AWS Common Runtime, Private Spaces: CloudHub, RTF, Hosted Runtime, PCE, ServiceMesh
RunTime Unit - Dyno smart container vs. Mule Workers
Deployment options: CloudHub, RTF, Hosted Runtime, PCE, ServiceMesh
Development: Polyglot (many languages), MuleFlow, DW: RAML, Java

## Security:

Heroku is great at deploying and running web apps in the cloud on a massive scale. Especially modern apps that follow the 12-Factor App methodology. Here is the list of awesome things Heroku provides for developers and businesses. Important to note in this article I discuss the Heroku platform in general. The reader should be clear there 2 types of licenses on this platform, Standard and Heroku Enterprise. **Some of the Enterprise features around organizations and security compliance apply to Enterprise only

1. Simple scalability via dyno app containers
2. Support for most programming languages
3. Pipelines for managing Changes promotion DEV QA PROD
4. Review apps to test ideas and validate with stakeholders
5. Support for CI/CD with GitHub
6. Easy DevOps and monitoring
7. Full-featured CLI for scripting automation of CICD process
8. Support for Enterprise Security & Industry Compliance
9. Marketplace with add-on components for extending the platform
    
What do all these features mean for Developers? To me, this means as a developer I can use skills I have in a language I like and use my favorite development tools to build apps and deploy them in the cloud.
The barrier to learning Heroku is relatively low since no need to learn new languages or dev tools and my workflow remains mostly the same. Heroku works with the concept of build-packs for each language + framework that enables, builds, and deploys apps on Heroku using any programming language as long as a build-pack is available. This can be Ruby, Java, Node, Python, or Server-side Swift, and many more language options. 

## DevOps & Deployment

Heroku environment can be connected directly to the GitHub repository to enable automated builds, providing CI/CD out of the box. No need to learn any other DevOps tools. Heroku can be used with external DevOps tools such as Green CI, Jenkins, or others. 
Heroku Pipelines can set up multiple environments for DEV, STAGE, and PROD, and follow your development process. The promotion of the application from Dev to Stage or Prod is a single button push or can be automated by CI/CD based on your source-control commits. 

## Runtime Environment

Heroku app development fits well with the [12-factor app methodology](https://12factor.net) to build modern cloud apps for scale. The base of the platform is [Heroku Dyno](https://devcenter.heroku.com/articles/dyno-runtime) which hosts app containers with allocated resources, CPU memory, etc. While the Heroku platform itself runs on  AWS users/developers do not have any direct access to AWS resources, all admin functions are done via Heroku admin UI or CLI.
An important fact is Heroku file storage is ephemeric, which means at run time there is available access to storage, but files stored are temporary and this storage can be deleted at any time after the app finished processing or scaled/reallocated to another dyno.  Therefore Heroku & [12-factor app](https://12factor.net) emphasizes stateless app design and any state information must be stored in Backing Services such as databases or external storage services.

Till now we discussed what Heroku can do for the developer and do it well. Now I will discuss things Heroku cannot do for you or it is simply not a good fit. One such case is Enterprise integrations and API Management or governance. Heroku is NOT an integration platform and does not provide any features to design and manage your APIs. Another area is doing complex data transformations or providing API Proxy or security.

These are things that iPaaS like MuleSoft are built for, managing and designing your APIs and managing API security and governance around API access. Another interesting factor is Cloud vs. On-Premise, which may sound strange to discuss actual hardware here. Integrations still largely exist to connect legacy data and SaaS-hosted data, as such the problem is where to put your Integrations. Heroku only offers 1 option is on the Cloud. MuleSoft being a flexible Integration platform offers multiple runtime options: CloudHub, RTF, or bare metal on-prem (necked-mule) and service mesh. This flexibility allows the enterprise to deploy API where it is needed without making major changes to the networks & security. While CloudHub is MuleSoft's cloud option that runs on AWS, the underlying infrastructure is similar to Heroku, other options allow deployments anywhere. RTF is a Kubernetes cluster appliance and Customer Hosted may be installed inside the data center or on AWS/Azure. 

## API Design

MuleSoft offers a robust API design system & tooling. The API Designer Center, RAML or OAS 2.0 & 3.0, and [Anypoint Exchange](https://www.mulesoft.com/exchange/?sort=featured) work together to deliver simple DX. These tools allow the quick build of API interfaces using RAML and Mocking service to publish on Exchange for feedback. This enables multiple teams to work in parallel delivering more value. The example the Mobile team needs to build a native app that needs some data for the mobile Experience API layer. This API can be made fast and delivered for validation by both teams and iterate on the design of this interface. At the same time, processing/system APIs can start to implement the interface while Mobile experience can use Mock service to start building the app and iterate with their stakeholders.
This process provides a rapid delivery of quality software because of the quick feedback loop with stakeholders at all levels. This ability to validate the Mobile experience in a real app before everything is built on the back end enables true agile development methods to come to life.

This aspect of API design is possible to achieve on Heroku but requires additional framework/s or external tools. One such example can be Swagger & OAS. External tools may be Apiary etc. While tools do exist it is all DIY developer effort, not forget the development team must be skilled in all these extra tools & frameworks that take a significant time/effort to learn and adopt into enterprise-grade development methodology. MuleSoft delivers all these built into the technology platform with documented playbooks to execute.

## API Management & Governance

Once we build an API time to run and manage, but more often enterprises are required to protect access for industry compliance, IP, PII, or other reasons. Open API is easy to serve but to grant controlled access requires well-designed secure infrastructure. This is where MuleSoft shines as best in class with [API manager](https://docs.mulesoft.com/api-manager/2.x/latest-overview-concept), [Exchange](https://www.mulesoft.com/exchange/?sort=featured), ACM, and underlying policies. We can complete our security requirements by simply applying existing policies, granting access to apps or people we need to, and protecting our assets from intruders. Developers can apply custom policies as well as standard ones, employ OAuth or SAML authentication, add rate limits to cover overload on back-end systems, etc.
These rich and simple features are difficult to get on other systems and again require additional tools and separate software packages that often do not work well together.
