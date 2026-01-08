# Problem Statement – Assignment 2

# 1. Where would you rate yourself on (LLM, Deep Learning, AI, ML). A, B, C [A = can code independently; B = can code under supervision; C = have little or no understanding]

I would rate myself as B in LLMs, Deep Learning, AI, and Machine Learning.

I have hands-on experience working with these areas through projects, internships, and my role as a Software Developer (AI), where I applied concepts in practical scenarios rather than only studying them theoretically. I am comfortable implementing solutions, understanding existing systems, and experimenting with models or tools under guidance when required.
At the same time, I am aware that these fields are vast, and I consider myself a continuous learner who improves by building projects, reading documentation, and learning from real-world use cases.


# 2. What are the key architectural components to create a chatbot based on LLM? Please explain the approach on a high-level

From my understanding, an LLM-based chatbot consists of multiple components that work together to generate meaningful and context-aware responses. I explored this architecture practically while building my project EcoFriend AI, where I implemented a local LLM-based assistant focused on sustainability-related queries.

In my project EcoFriend AI, the interaction starts at a simple Streamlit-based user interface where the user submits a query. This input is passed to the backend logic, which processes the request and interacts with a locally hosted language model. I used the llama_cpp library to load a Mistral-based instruction-tuned model, and the user query is provided as a prompt to generate a response.

The backend controls parameters such as context length and token limits to ensure meaningful and concise responses before sending the output back to the user interface. Working on this flow helped me understand how different components - user interface, backend logic, and the LLM work together in a complete chatbot system, resulting in responses that are both fluent and relevant to the user’s intent.


# 3.Please explain vector databases. If you were to select a vector database for a hypothetical problem (you may define the problem) which one will you choose, and why?

Vector databases are used to store data in the form of numerical vectors, which represent the semantic meaning of text or other data.

Instead of searching using exact keywords, vector databases allow similarity-based search,making them especially useful for applications such as semantic search, recommendation systems, and LLM-based chatbots.

I have worked with vector databases in my projects,including FAISS in my EcoFriend AI project and Chroma in a company project at OneTuZa for a student-focused application. In EcoFriend AI, FAISS was used to retrieve relevant sustainability-related content before generating responses, while in the OneTuZa student app, Chroma was used to manage and query embeddings as part of an AI-driven learning feature.

For a hypothetical problem such as building a chatbot that answers questions from a collection of school or educational documents, I would choose the vector database based on the deployment requirements. I would prefer FAISS for local development or lightweight deployments because it is open-source, fast, and easy to integrate with Python. On the other hand, Chroma is more suitable when persistence, structured metadata, and tighter integration with application workflows are required, as I experienced in the OneTuZa project.

