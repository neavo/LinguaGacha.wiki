## 🧠 What It Is

`Function Settings` collects global settings for languages, requests, and save locations. Changes are saved automatically.

> 💡 Model settings, such as the API key, token limits, and concurrency, are in [[Model Management](https://github.com/neavo/LinguaGacha/wiki/ModelManagementEN)]

## ⚙️ Settings

| Setting | Default | Description |
|:---|:---|:---|
| `Source Language` | Japanese | Source language of the current project |
| `Target Language` | Chinese | Target language of the current project |
| `Preceding Context Entries` | `0` | Extra preceding entries sent with each translation task, `0` = disabled |
| `Following Context Entries` | `0` | Extra following entries sent with each translation task, `0` = disabled |
| `Request Timeout` | `180` | Maximum seconds to wait for a model reply. The task fails after that |
| `Project Save Location` | `Choose every time` | Where the `.lg` file is saved when you create a project |
| `Translation Save Location` | `Next to the project file` | Where translation files are saved when you generate translations |
| `Open Output Folder When Translation File Is Generated` | Off | Opens the output folder after translations are generated |

## 🌐 Source and Target Language

Languages belong to the project. Each project keeps its own.

- When you create a project, `Project Languages` opens after you click `Create Project`. Choose the languages there. The next new project uses this choice by default
- To change the languages of an existing project, open it and change them in `Function Settings`
- You cannot change the languages when no project is open or while a task is running

## 📖 Preceding / Following Context Entries

During translation, nearby entries are sent to the model as reference, which helps it understand the context.

- Applies to `Start Translation` on the `Workbench` and to AGENT's `Help me translate the full text`
- Reference entries count as input and increase token usage
- Not used with `SakuraLLM` models

## 💾 Save Locations

**Project Save Location**

| Option | Effect |
|:---|:---|
| `Choose every time` | Asks for a location each time you create a project |
| `Fixed directory` | Saves to a chosen folder. You pick the folder when you switch to this option |
| `Next to source files` | Saves to the folder of the source files |

**Translation Save Location**

| Option | Effect |
|:---|:---|
| `Choose every time` | Asks for a location each time you generate translations |
| `Fixed directory` | Saves to a chosen folder. You pick the folder when you switch to this option |
| `Next to the project file` | Saves to the folder of the `.lg` file |

> 💡 In [[CLI Mode](https://github.com/neavo/LinguaGacha/wiki/CLIModeEN)], languages and the output folder come from command arguments. The languages and save locations here do not apply
