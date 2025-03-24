Microservices frameworks (Why I'm interested in DAPR)

| Technology         | Type                              | Best For                                            | When to Use                                                                                          | Last Updated                       |
| ------------------ | --------------------------------- | --------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------- |
| SteelToe           | .NET Microservices Framework      | Resilience, observability, Spring Cloud integration | Building microservices in .NET with cloud-native patterns                                            | Active (2024)                      |
| Legion (Microsoft) | Distributed Application Framework | Highly scalable, event-driven microservices         | When you need a framework for building distributed .NET applications with actor-like capabilities    | Active (2024)                      |
| Tye                | Microservices Developer Tool      | Local development & service orchestration           | Running multiple microservices locally without managing infrastructure                               | Experimental (last updated 2023)   |
| Dapr               | Microservices Runtime             | Cross-platform microservices communication          | When you want state management, pub/sub, and service discovery without locking into a cloud provider | Active (2024)                      |
| Aspire             | Cloud-Native .NET Model           | .NET-focused cloud-native applications              | When you need an opinionated cloud-native development experience for .NET                            | Active (2024)                      |
| Orleans            | Distributed Actor Model           | Stateful distributed applications                   | When building apps with distributed state (e.g., gaming, IoT)                                        | Active (2024)                      |
| Docker             | Containerization Platform         | Packaging and running applications in containers    | When you need portability and consistency in deployment                                              | Active (2024)                      |
| Kubernetes         | Container Orchestration           | Managing containers at scale                        | When deploying and scaling microservices in production                                               | Active (2024)                      |
| App Container      | General Container Technology      | Application isolation                               | When you need lightweight and portable deployment                                                    | Varies (depends on implementation) |
| Container Instance | Serverless Container Execution    | Running single-use or on-demand containers          | When you need quick, serverless container execution without orchestration                            | Active (2024)                      |

Dapr is a great tool to learn first, especially if you're working with microservices and cloud-native applications. Here’s why:

✅ Most Versatile – Works with any language (.NET, Python, Java, Go, etc.).

✅ Industry Adoption – Used by major companies, part of CNCF.

✅ Simplifies Microservices – Handles state management, service discovery, pub/sub messaging, and observability.

✅ Cloud-Agnostic – Works with Kubernetes, Docker, Azure, AWS, Google Cloud, or even locally.


(Microsoft) AI Frameworks

| **Framework/Platform**           | **Description**                                                                                                                                                                                                                                         | **Last Update** |
|----------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------|
| **Azure OpenAI Service**         | Provides API access to OpenAI's advanced models like GPT-4, Codex, and DALL·E, enabling tasks such as text generation, code completion, and image creation. Hosted on Azure for scalability and security.                                               | January 2025 ([reuters.com](https://www.reuters.com/technology/artificial-intelligence/microsoft-rolls-out-deepseeks-ai-model-azure-2025-01-29/?utm_source=chatgpt.com)) |
| **Azure Machine Learning (Azure ML)** | A comprehensive platform for building, training, and deploying custom machine learning models. Supports the entire ML lifecycle with integration into Azure services for streamlined data processing and analysis.                                         | Ongoing updates |
| **Copilot Studio**               | A low-code/no-code tool for creating AI-powered applications within Microsoft products like Power Apps, Teams, and Office applications. Simplifies AI development, allowing business users to build intelligent applications with minimal coding.             | September 2024 ([axios.com](https://www.axios.com/2024/09/16/microsoft-updates-ai-agents-copilots?utm_source=chatgpt.com)) |
| **ML.NET**                       | An open-source machine learning library for .NET developers, enabling the creation of custom ML solutions using C# or F#. Supports tasks like classification, regression, and recommendation systems, with cross-platform support.                             | November 2024 ([multiplatform.ai](https://multiplatform.ai/microsoft-ml-net-3-0-elevating-deep-learning-capabilities-for-business-success/?utm_source=chatgpt.com)) |
| **DeepSpeed**                    | An open-source deep learning optimization library designed to reduce computing power and memory usage when training large distributed models. Features the Zero Redundancy Optimizer (ZeRO) for efficient training of models with trillions of parameters.        | January 2025 ([theverge.com](https://www.theverge.com/notepad-microsoft-newsletter/603170/microsoft-deepseek-ai-azure-notepad?utm_source=chatgpt.com)) |
| **ONNX (Open Neural Network Exchange)** | An open-source format for representing machine learning models, promoting interoperability between different frameworks. Allows models trained in various frameworks to be transferred and run across diverse environments.                                           | Ongoing updates |
| **Azure Cognitive Search**       | A cloud-based service providing indexing and querying capabilities for data uploaded to Microsoft servers. Offers AI-powered enrichments to extract text from images and other unstructured data sources, enhancing searchability.                               | Ongoing updates |
| **Microsoft Cognitive Toolkit (CNTK)** | A deprecated deep learning framework developed by Microsoft Research, previously used for describing neural networks as computational steps via a directed graph.                                                                                                       | Deprecated |
| **AutoGen**                      | A multi-agent AI framework that enables large language models (LLMs) to collaborate and automate workflows, facilitating complex problem-solving through AI agent cooperation.                                                                                  | November 2024 ([techcommunity.microsoft.com](https://techcommunity.microsoft.com/blog/machinelearningblog/the-evolution-of-ai-frameworks-understanding-microsofts-latest-multi-agent-syste/4339739?utm_source=chatgpt.com)) |
| **Semantic Kernel**              | An AI orchestration framework that integrates LLMs into applications and workflows. Supports prompt chaining, memory management, and AI plugin development, working with languages like Python and C#, and services like Azure OpenAI.                               | October 2024 ([infoq.com](https://www.infoq.com/news/2024/10/dotnet-ai-integration-libraries/?utm_source=chatgpt.com)) |
| **AI Foundry**                   | A Microsoft initiative aimed at building custom AI models for businesses, focusing on fine-tuning LLMs and embedding them into enterprise solutions to democratize AI development within organizations.                                                              | January 2025 ([theverge.com](https://www.theverge.com/2025/1/17/24345865/microsoft-ai-announcements-2025-notepad?utm_source=chatgpt.com)) |

Semantic Kernel is great if...

✅ You want to integrate AI (LLMs) into apps and workflows easily.

✅ You need prompt chaining, memory, and AI plugins out of the box.

✅ You’re working with C# (.NET) or Python.

✅ You're using Microsoft tools (Azure OpenAI, Copilot, etc.).






































































