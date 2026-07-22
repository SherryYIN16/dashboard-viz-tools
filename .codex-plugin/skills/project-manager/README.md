# Generate Useful Readme

The ultimate project architect—Automate your documentation, validate project structure, and enforce engineering standards with a single command.

## 🚀 Why this project?
Tired of writing boilerplate documentation and manually creating project folders? **Generate Useful Readme** acts as your automated project architect. It ensures your projects are professional, standardized, and audit-ready from the very first minute.

## ✨ Core Features
- **Smart Template Engine**: Automatically generates a professional `README.md` tailored to your project.
- **Directory Validator**: Scans and enforces a standardized structure (e.g., /assets, /docs) to keep projects predictable.
- **Skill-Based Architecture**: Fully modular design—add new automation skills by simply dropping YAML files into the directory.

## 🛠 Usage
1. **Install**: Copy the `.codex-plugin` folder into your project root.
2. **Configure**: Edit `project-manager.yaml` to define your project philosophy, feature list, and folder structure.
3. **Generate**: Trigger the `project-manager` skill to automatically scaffold directories and generate a polished, standardized `README.md`.

## 📂 Project Structure
| Path | Description |
| :--- | :--- |
| `.codex-plugin/` | Codex Skill registry and plugin manifest. |
| `skills/` | Individual automation skill definitions. |
| `project-manager/` | The management engine for docs and structure. |
| `README.md` | Project entry instructions. |
| `setup-project.ps1`| Standardized environment setup and sync script. |

## 💡 Project Philosophy
- **Engineering-First**: Documentation is part of the code, not an afterthought.
- **Automate Everything**: If a task takes more than a minute, build a Skill for it.
- **Standardization**: Uniform project structure ensures cross-project consistency.

## 📜 License
MIT
