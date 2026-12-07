# Connect to Remote Agents with the A2A Protocol (Azure)

Build remote AI agents on Microsoft Foundry that discover and talk to each other using the **Agent2Agent (A2A) protocol**. The solution helps a technical writer prepare a developer blog post: one agent writes the title, another writes the outline, and a routing agent coordinates them.

**Level:** 300 · **Language:** Python 3.13 · **Model:** gpt-5

## Architecture

![Architecture diagram](Screenshots/1-architecture-diagram.png)

| Component | Role |
|---|---|
| `client.py` | Takes the user's prompt and sends it to the routing agent |
| Routing agent | Reads the remote agent cards and delegates tasks with a `send_message` function tool |
| Title agent | Suggests a blog post title |
| Outline agent | Writes a 4–6 section outline |
| `run_all.py` | Starts the three local servers, checks their health, then starts the client |

**Request flow:** user → client → routing agent (`POST /message`) → A2A request → title or outline agent → response back to the user.

## A2A concepts used

- **Agent Skill:** what an agent can do
- **Agent Card:** metadata that makes an agent discoverable (name, URL, skills, capabilities)
- **Agent Executor:** connects incoming A2A requests to the Foundry agent
- **Task and TaskUpdater:** report progress and completion to the caller

## Prerequisites

- An active [Azure subscription](https://azure.microsoft.com/free/)
- [Visual Studio Code](https://code.visualstudio.com/) with the **Foundry Toolkit** (AI Toolkit) extension
- [Python 3.13](https://www.python.org/downloads/) (3.14 is not supported yet)
- [Git](https://git-scm.com/downloads)
- [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli)

## Project structure

The starter code comes from [MicrosoftLearning/mslearn-ai-agents](https://github.com/MicrosoftLearning/mslearn-ai-agents), in `Labfiles/09-build-remote-agents-with-a2a/python`.

```text
python/
├── outline_agent/
│   ├── agent.py
│   ├── agent_executor.py
│   └── server.py
├── routing_agent/
│   ├── agent.py
│   └── server.py
├── title_agent/
│   ├── agent.py
│   ├── agent_executor.py
│   └── server.py
├── .env
├── client.py
├── requirements.txt
└── run_all.py
```

## Steps

### 1. Create a Foundry project

1. In VS Code, install the **Foundry Toolkit** extension and sign in to Azure.
2. Select **Create Project** under **Microsoft Foundry Resources**.
3. Choose your subscription and resource group, then name the project.

![Foundry Toolkit extension](Screenshots/01-foundry-project/01-foundry-project.png)

### 2. Deploy a model

1. Open the Model Catalog and find **gpt-5**.
2. Deploy it with the name `gpt-5` and type **Global Standard**.
3. Right-click the project and select **Copy Project Endpoint**.

![gpt-5 deployment details](Screenshots/02-model-deployment/02-model-deployment.png)

### 3. Clone the code and set up the environment

```powershell
git clone https://github.com/MicrosoftLearning/mslearn-ai-agents.git
cd mslearn-ai-agents/Labfiles/09-build-remote-agents-with-a2a/python
python -m venv labenv
.\labenv\Scripts\Activate.ps1
pip install -r requirements.txt
```

In `.env`, set your project endpoint and model deployment name. Keep the server URL and port values that are already there.

```text
PROJECT_ENDPOINT="<your-project-endpoint>"
MODEL_DEPLOYMENT_NAME="gpt-5"
```

![Lab folder in VS Code](Screenshots/03-clone-and-setup/03-clone-and-setup.png)

![Installing Python packages](Screenshots/requirements.txt.png)

### 4. Create a discoverable agent

1. In `title_agent/agent.py`, create the `AgentsClient`, the title agent, a thread, the user message and the run.
2. In `title_agent/server.py`, define the agent skills, agent card, executor, request handler and A2A application.

![Title agent client code](Screenshots/04-discoverable-agent/4a-title_agent-agent.py%20.png)

![Title agent skills](Screenshots/04-discoverable-agent/4b-title_agent-server.py.png)

### 5. Enable messages between the agents

1. In `routing_agent/agent.py`, get the remote agent's client, build the payload, wrap it in a `SendMessageRequest` and send it.
2. In `title_agent/agent_executor.py`, add the code in this order, so that `responses` exists before it is used:

```python
# Get the title agent
agent = await self._get_or_create_agent()

# Update the task status
await task_updater.update_status(
    TaskState.working,
    message=new_agent_text_message('Title Agent is processing your request...', context_id=context_id),
)

# Run the agent conversation
responses = await agent.run_conversation(user_message)

# Update the task with the responses
for response in responses:
    await task_updater.update_status(
        TaskState.working,
        message=new_agent_text_message(response, context_id=context_id),
    )

# Mark the task as complete
final_message = responses[-1] if responses else 'Task completed.'
await task_updater.complete(
    message=new_agent_text_message(final_message, context_id=context_id)
)
```

![Retrieve the remote agent client](Screenshots/05-agent-messaging/5a-Retrieve%20the%20remote%20agent%E2%80%99s%20A2A%20client.png)

![Construct the payload](Screenshots/05-agent-messaging/5b-Construct%20the%20payload%20to%20send%20to%20the%20remote%20agent.png)

![Wrap in SendMessageRequest](Screenshots/05-agent-messaging/5c-SendMessageRequest%20object%20.png)

![Send the message](Screenshots/05-agent-messaging/5d-Send%20the%20message%20to%20the%20remote%20agent%20client%20.png)

![Completed send_message method](Screenshots/05-agent-messaging/discover-send%20messages%20to%20title%20agent.png)

### 6. Run and test

```powershell
az login
python run_all.py
```

When the prompt appears, enter:

```text
Create a title and outline for an article about React programming.
```

Enter `quit` to stop the servers, then `deactivate` to leave the virtual environment.

![Servers started](Screenshots/06-test-application/06a-test-application.png)

![Agent response, part 1](Screenshots/06-test-application/06d-prompt-output-1.png)

![Agent response, part 2](Screenshots/06-test-application/06e-prompt-output-2.png)

![Agent response, part 3](Screenshots/06-test-application/06f-prompt-output-3.png)

![Exiting the program](Screenshots/06-test-application/06g-exiting-program.png)

### 7. Clean up

To avoid further charges, delete the resource group in the [Azure portal](https://portal.azure.com).

![Clean up](Screenshots/07-cleanup/07-delete-resource-group.png)

## Acknowledgement

Based on the Microsoft Learn lab *Connect to remote agents with A2A protocol*.

---
## 👤 Author

**Narasimha Murthy** — AI/ML Engineer: 🔗 [LinkedIn](https://www.linkedin.com/in/mmurthy25) · 💻 [GitHub](https://github.com/ms-murthy)
 

⭐ If this project helped you, consider starring the repo!
