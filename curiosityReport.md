# Curiosity Report - Github Actions vs Azure Data Factory

For my job, I've become familiar with using Azure Data Factory. Primarily, I use it to extract data from software that our client uses (via API). I then push it through an Azure Data Factory pipeline in order to polish the data and upload it to the proper database (for use within our product/dashboard for the client). Essentially taking it from a bronze -> silver -> gold level of usability/presentation.

During this course, we've talked a lot about automation. This has led me to wonder what the pros and cons are between something like Azure Data Factory, and automation tools we use in our course (like Github Actions).

## Experiments Conducted

Luckilly, I have access to Azure for work, and have been able to become quite familiar with it. With this, I didn't fully conduct formal experiments. However, I did compare the processes to extract data via API and transform it. ADF's pipelines are far simpler and easier to setup. However, the tools while simple are more limiting.

## Questions To Be Answered:

- Which is more cost effective?
- Which is easier to implement?
- What factors should be considered when deciding between the two?
- Can you use both together?

## 1. Which is more cost effective?

**Azure Data Factory:**

ADF uses a consumption-based pricing model (aka you pay for the resources and operations used by your pipelines).
For example, a pipeline that runs several times a day and transfers large amounts of data will generally cost more than a small pipeline that runs once a day. One advantage of ADF is that many of its capabilities are already built into the platform. You don't necessarily need to develop your own API connections, data movement functionality, or orchestration processes. This makes it generally a low-code solution (especially helpful for people who are more focused on analytics and such).

**GitHub Actions:**

GitHub Actions primarily charges based on the amount of time workflows spend running on GitHub-hosted runners. A runner is essentially a virtual machine that executes your workflow. This can make GitHub Actions very inexpensive for smaller automation projects, especially if you're already using GitHub and have unused execution minutes. However, there are additional considerations. If your scripts require more processing power, longer execution times, or additional cloud infrastructure, those costs can increase.

**My takeaway:**

GitHub Actions can be more cost effective for smaller, code-based automation tasks. For example, if all you need to do is call an API, run a Python script, and upload the results to a database, GitHub Actions could be a relatively inexpensive solution.

However, as the amount of data and complexity increases, ADF may become more cost effective. Its built-in data integration tools can save a considerable amount of development time and reduce the need for additional infrastructure.

It's also important to consider the cost of maintaining the solution, not just the cost of running it. Something that is cheaper to execute isn't necessarily cheaper to develop and maintain.

## 2. Which is easier to implement?

**Azure Data Factory:**

One of the biggest advantages of ADF is its visual interface. Users can create pipelines by dragging and dropping activities into a workspace and connecting them together. For someone working primarily with data, this can make ADF relatively easy to learn and implement. You don't necessarily need to write large amounts of code to accomplish common data integration tasks.

**GitHub Actions:**

GitHub Actions takes a different approach. Rather than creating workflows through a visual interface, users typically define their workflows using YAML files. These files describe when a workflow should run, what environment it should use, and which commands or scripts should execute. The advantage is that GitHub Actions is extremely flexible. You can automate almost anything that can be accomplished through code. The disadvantage is that you have to build more of the functionality yourself. For example, you may need to write code to handle API authentication, pagination, data cleaning, database connections, and error handling.

**My takeaway:**

I would say ADF is generally easier to implement when working with traditional data extraction, transformation, and loading processes.

GitHub Actions is generally easier when automating tasks that already involve code, such as running tests, executing scripts, or deploying applications.

If you're comfortable with Python and YAML, GitHub Actions can be relatively straightforward. However, if you're trying to build a complex data pipeline from scratch, ADF provides many useful features that would otherwise require additional development.

## 3. What factors should be considered when deciding between the two?

**Complexity of the Workflow:**

This is probably one of the biggest factors. If the task is relatively simple, such as calling one API, cleaning some data, and uploading it to a database, GitHub Actions could work perfectly fine. However, if you're working with multiple APIs, different authentication methods, complex transformations, and several database destinations, ADF would likely be a better choice. The more complex the data integration process becomes, the more valuable ADF's built-in functionality becomes.

**Amount of Data Being Processed:**

Another important consideration is how much data needs to be moved and processed. For smaller datasets, a Python script running through GitHub Actions might be sufficient. However, as the amount of data increases, you need to consider processing power, memory, execution time, and scalability. ADF is designed specifically for managing data movement and integration at scale. GitHub Actions can also process substantial amounts of data, but you may eventually need additional infrastructure or services to handle larger workloads efficiently.

**Integration With Other Technologies:**

It's also important to consider what technologies your organization already uses. If your company primarily operates within the Azure ecosystem, ADF has a natural advantage. It integrates with many other Azure services, including Azure SQL Database, Azure Blob Storage, Azure Data Lake Storage, and Azure Databricks. GitHub Actions has a different focus. It integrates particularly well with GitHub repositories, development tools, and software deployment processes. However, GitHub Actions can still interact with Azure services. You could use it to execute Python scripts that connect to Azure databases or even deploy changes to Azure resources.

**Monitoring and Reliability:**

When automating business processes, it's important to know whether those processes are actually working. ADF provides monitoring tools specifically designed for data pipelines. GitHub Actions provides workflow logs, execution histories, and job statuses. Both tools can be reliable, but ADF provides a more specialized environment for monitoring data integration processes.

**Security:**

Security is especially important when working with client data. Both platforms provide ways to manage credentials and securely connect to external services. ADF can integrate with Azure Key Vault and managed identities, while GitHub Actions supports encrypted secrets and authentication through Github secrets and such. When choosing between the two, you should consider API authentication requirements, database permissions, network restrictions, and how sensitive client information will be handled.

**Long-Term Maintenance:**

Finally, consider how much work will be required to maintain the automation over time. With GitHub Actions, you may need to maintain Python scripts, dependencies, YAML workflow files, API integrations, database connections, and error-handling logic. With ADF, much of the orchestration and data movement functionality is already provided. Neither solution is maintenance-free, but the amount of custom code required can make a significant difference as the project grows.

## 4. Can you use both together?

One thing I found particularly interesting while researching these tools is that they don't necessarily have to be used independently. In fact, GitHub Actions and ADF can complement each other quite well. For example, you could use GitHub Actions to manage and test the code associated with your data pipelines, while ADF handles the actual data extraction, transformation, and loading.

## Final Thoughts

After comparing the two tools, I don't think there is necessarily a clear winner. They both have their advantages, and the best choice depends on what you're trying to accomplish.

If I were choosing a tool specifically for extracting data from client applications, transforming it, and loading it into databases, I would lean toward Azure Data Factory.

It was designed for that exact purpose, and its built-in connectors, scheduling, monitoring, and transformation capabilities make it a very convenient solution.

However, I would still want to become familiar with GitHub Actions.

GitHub Actions offers a lot of flexibility, especially when working with Python scripts, software development, and deployment processes. It can also be a very inexpensive option for smaller automation tasks.

Ultimately, I think the biggest takeaway is that not all automation tools are designed to solve the same problems.

Azure Data Factory specializes in automating data integration, while GitHub Actions specializes in automating software development workflows.

Rather than viewing them as competing tools, I think it's more useful to understand what each one does well and recognize situations where using both could provide the best solution.
