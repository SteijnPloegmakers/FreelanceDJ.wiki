# Main Question
### How to deal with secrets in software development?

## Sub Questions
* What are secrets in software development?
* What are challenges when managing secrets in software development?
* Which secret manager tools are there?
* How do other organizations deal with secrets in software development?


### What are secrets in software development?
#### Note: To answer this question i used the library strategy of the DOT-Framework.
As the name says, secrets in applications things in the application a developer wants to keep secret, such as passwords, API Keys and digital certificates. These secrets will most of the time be used for Indentity and Acces Management (IAM). Because of that, its protection becomes an essential part of the access control, especially in cases where the application has access rights to business-critical services and systems. For developer teams, the challenge of managing application secrets is particularly relevant, because to not slow down the pace of application delivery, some developers tend to store some application secrets in the code. While this is often done for comfort, it would be a serious mistake to do so because it potentially exposes information that people can use to expand their privileges and gain unauthorized access to systems and applications. Attempting to hide application secrets in configuration files or as environment variables leaves these secrets sensitive to theft and ultimately increases risk.

### What are challenges when managing secrets in software development?
#### Note: To answer this question i used the library strategy of the DOT-Framework.
Managing secrets involves some difficulties, like for example:

* **THE LACK OF VISIBILITY.** With the integration of the IT-Infrastructure to the cloud, the number of resources, applications and accounts changes constantly. Because of that the place where the secrets are stored will also change. To keep a organization secure, it is very important to know where exactly the data is stored. The lack of visibility can also cause obstacles to manage these resources, or when going trough an audit.

* **THE LACK OF MANAGEMENT POLICIES.** To meet the criteria of security regulations, and to control the phases of a secret, companies must have rules defined in their security policy, which is not always the case.

* **MANUAL MANAGEMENT.** Most organizations do not use automated secret management to manage their digital credentials. Because of that, they delay the process of managing their secrets and make the storage of those secrets much more vulnerable.

### Which secret manager tools are there?
#### Note: To answer this question i used the library strategy of the DOT-Framework.
There are a lot of secret manager tools so we will have a look at a couple of the biggest in the world.

* **HashiCorp Vault.** HashiCorp Vault lets development teams store, manage, and controll acces tokens, passwords, encryption keys, and certificates. This is achieved trough multiple acces methods such as a user-friendly interface, the console, or via an API making it easy to user for each kind of user.

* **Spectral Secret Scanner.** Secrets management tools are amazing for keeping everyting in one place. They give development teams a clear view of the secrets which are currently used. However, you cannot rely on secret management tools alone. Secret scanning is also a critical component of a secure software development lifecycle so that you can avoid leaks that secret management tools cannot detect. Spectral Secrets Scanner is a scanning tool that alerts you to any secrets or vulnerabilities. It allows you to monitor your code and find defend against exposed API keys, tokens, credentials and high risk security misconfigurations.
 
* **AWS Secrets Manager.** AWS understands the importance of keeping secrets safe and under control. AWS Secrets Manager lets you rotate, manage and retrieve your secrets with ease. And if you already use software development processes within the AWS ecosystem, then AWS Secrets Manager is even easier to integrate into you workflow. Features of AWS Secret Manager includes secrets encryption, Secrets Manager API, and client-side caching libraries. IF an Amazon VPC is configured, it will also keep the traffic within the AWS network.

* **Cloud KMS.** Cloud Key Management System, or Cloud KMS, is Google Cloud's version of secret management. Cloud KMS aims to centralize key management in a scalable and really fast way with a high degree of compliance, privacy and security. Features of Cloud KMS are for example, creating, rotating and destroying cryptographic keys. And there is also a option of creating an automated security policy that lets you approve or deny access to keys.

* **Microsoft Azure Key Vault.** If your software runs on Azure, Microsoft has made Azure Key Vault to ensure that all your secrets are managed in one single repository. This includes keys, certificates, connectionstrings, and passwords. Similar to Cloud KMS, it can also let you create and import encryption keys into the vault for management. In addition you can also automate SSL/TLS certificate renewals and rotation so that your connection always stays secure.

### How do other organizations deal with secrets in software development?
#### Note: To answer this question i used the field strategy of the DOT-Framework.
organizations each deal with some different ways of managing secrets. Down here you will see a couple of big organizations and some examples on how they manage secrets.

* **Microsoft Visual Studio Code.** Microsoft Visual Studio Code is one of the most popular IDE's in the software development world. They manage their open source project on GitHub, and because of that i could take a look on where they store their secrets which they use in their GitHub Actions. In their GitHub Actions, they use the GitHub secrets manager for their secrets. These secrets can only be changed or deleted when you are part of the contributers wihin the repository. 

* **International Business Management (IBM).** International Business Management (IBM) is a big organization that became popular with their IBM Personal Computer. Their key activities are designing and selling computer hardware, -software,- technology and services within the IT-Section. They also manage their project on GitHub, and that gave me a chance to see where they save the secrets for their GitHub Actions, which they also use GitHub secrets for.

* **Zoom Video Communication (Zoom).** Zoom is a big organization that helps other organizations to bring their teams together in a steady environment and help them get more things done. They have an easy, reliable cloud platform for video, voice, content sharing, and chat that runs across mobile devices, desktops, telephones, and room systems. Zoom uses AWS Secrets Manager to store their secrets used by their applications on AWS and on-premises.

* **GitHub, Inc.** GitHub is a provider of internet hosting for software development and version control using Git. It offers the distributed version control and source code management functionality of Git, plus its own features. GitHub uses HashiCorp vault for managing their secrets and environment variables.

# Conclusion
When looking back at the question: How to deal with secrets in Software development? The answer would be that, you could store them in a config file or somewhere else inside of the application, but that would not be smart due to the availability and vulnerability of those secrets. When you publish your application on for example GitHub, other people will be able to find those secrets and misuse them. So to manage secrets in a safe way you need to use a Secrets Manager like for example AWS Secrets Manager or HashiCorp Vault. If you look at other big open source projects like Zoom or International Business Machine (IBM) for example, they also use a well known secrets manager to store their secrets.

# Bronnen
* Blackwood, D. (2022, 2 september). What Is Gitflow and Why Should You Use It? Software Planet Group. https://softwareplanetgroup.co.uk/what-is-gitflow/
* Team, S. B. (2022, 12 mei). How to Properly Manage Secrets in Development Projects. senhasegura. https://senhasegura.com/challenges-to-manage-secrets-in-development-projects/
* Katz, E. (2022, 27 januari). Top 9 Secret Management Tools for 2022. Spectral.
 https://spectralops.io/blog/top-9-secret-management-tools-for-2022/
* Microsoft. (z.d.). GitHub - microsoft/vscode: Visual Studio Code. GitHub. https://github.com/microsoft/vscode
* Wikipedia-bijdragers. (2022, 26 oktober). IBM. Wikipedia. https://nl.wikipedia.org/wiki/IBM
* International Business Machines. (z.d.). GitHub. https://github.com/IBM
* AWS Secrets Manager Customers | Amazon Web Services. (z.d.). Amazon Web Services, Inc. https://aws.amazon.com/secrets-manager/customers/
* HashiCorp. (z.d.). GitHub | HashiCorp Tech Partner. https://www.hashicorp.com/partners/tech/github

