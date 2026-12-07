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

### 2. Deploy a model

1. Open the Model Catalog and find **gpt-5**.
2. Deploy it with the name `gpt-5` and type **Global Standard**.
3. Right-click the project and select **Copy Project Endpoint**.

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

### 4. Create a discoverable agent

1. In `title_agent/agent.py`, create the `AgentsClient`, the title agent, a thread, the user message and the run.
2. In `title_agent/server.py`, define the agent skills, agent card, executor, request handler and A2A application.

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

### 7. Clean up

To avoid further charges, delete the resource group in the [Azure portal](https://portal.azure.com).

## Screenshots

| Step | Folder |
|---|---|
| 1. Foundry project | [Screenshots/01-foundry-project](Screenshots/01-foundry-project) |
| 2. Model deployment | [Screenshots/02-model-deployment](Screenshots/02-model-deployment) |
| 3. Clone and setup | [Screenshots/03-clone-and-setup](Screenshots/03-clone-and-setup) |
| 4. Discoverable agent | [Screenshots/04-discoverable-agent](Screenshots/04-discoverable-agent) |
| 5. Agent messaging | [Screenshots/05-agent-messaging](Screenshots/05-agent-messaging) |
| 6. Test the application | [Screenshots/06-test-application](Screenshots/06-test-application) |
| 7. Clean up | [Screenshots/07-cleanup](Screenshots/07-cleanup) |

## Acknowledgement

Based on the Microsoft Learn lab *Connect to remote agents with A2A protocol*.
