# Automation with Ansible

A hands-on learning journal documenting my progress in configuration management and infrastructure automation with Ansible.

## About This Repository

This repository contains learning notes, practical exercises, command references, troubleshooting notes, and project work for studying Ansible. The chapter folders are organized around the learning sequence; detailed lab instructions and observed results belong in the relevant chapter notes as they are added.

The goal is to understand how Ansible can automate routine administration tasks across multiple managed nodes in development and operations workflows.

## Learning Objectives

- Explain what Ansible is and identify common automation use cases.
- Describe Ansible's architecture and how a control node communicates with managed nodes.
- Distinguish Ansible from Ansible Core and understand the role of collections.
- Install and configure Ansible for a learning environment.
- Manage inventories, connections, variables, and reusable configuration.
- Write and run ad hoc commands and playbooks safely.
- Use roles and other organization techniques to make automation reusable.
- Validate changes and troubleshoot common execution problems.

## Learning Roadmap

| No. | Topic | Progress |
|---|---|---|
| 01 | Introduction to Ansible | To document |
| 02 | Ansible Fundamentals | To document |
| 03 | Installing Ansible | To document |
| 04 | Ansible Administration I | To document |
| 05 | Ansible Administration II | To document |
| 06 | Ansible Administration III | To document |

> Update the progress values based on completed lessons and practical work. The chapter directory names provide the current roadmap; this README does not claim that exercises have already been completed.

## Topic Guides

The summaries below are a guide to the chapter folders, based on their names. Add the course-specific material, commands, actual outputs, and troubleshooting findings to each chapter as the work is completed.

### 01 — Introduction to Ansible

- **Learning Objectives:** Define Ansible, explain why automation is useful, and identify common use cases.
- **Key Concepts:** Configuration management, task automation, idempotence, control node, managed nodes, and agentless operation.
- **Commands Reference:** No command reference is established yet; add the introductory commands and examples from the course here.
- **Hands-on Practice:** Use the chapter folder for introductory exercises and record the environment and steps followed.
- **Expected vs. Actual Results:** Document what the exercise is intended to demonstrate, then record the actual output and any differences.
- **Troubleshooting:** Record setup, terminology, and connectivity questions encountered during introductory exercises.
- **Key Takeaways:** Summarize where Ansible fits in an automation workflow and what it manages.

### 02 — Ansible Fundamentals

- **Learning Objectives:** Understand the basic Ansible workflow and use foundational automation concepts.
- **Key Concepts:** Inventory, modules, ad hoc commands, playbooks, tasks, YAML, variables, and idempotent execution.
- **Commands Reference:** Add verified examples for `ansible`, `ansible-playbook`, and any inventory or configuration commands used in the lessons.
- **Hands-on Practice:** Build a small inventory and practice running a simple task or playbook against an authorized lab host.
- **Expected vs. Actual Results:** Check that the intended hosts are targeted and that a second run behaves as expected; record actual output.
- **Troubleshooting:** Check YAML indentation, inventory host/group names, connection settings, and whether the required module is available.
- **Key Takeaways:** Ansible describes desired changes and uses modules to apply them to selected hosts; validate both the target set and result.

### 03 — Installing Ansible

- **Learning Objectives:** Install Ansible in the course's supported environment and verify that the command-line tools are available.
- **Key Concepts:** Control-node requirements, installation methods, package versions, Python dependencies, and the distinction between `ansible-core` and an Ansible community package/distribution.
- **Commands Reference:** Add the exact installation and version-check commands used by the course and target operating system.
- **Hands-on Practice:** Follow the installation lab, check the installed version, and verify that a test inventory can be parsed.
- **Expected vs. Actual Results:** Record the operating system, installation method, version, and verification output; do not assume all environments produce identical versions.
- **Troubleshooting:** Check package-manager errors, Python or PATH issues, unsupported platform instructions, and mismatches between the installed version and course examples.
- **Key Takeaways:** Installation steps depend on the control-node platform and packaging choice; capture versions so later results are reproducible.

### 04 — Ansible Administration I

- **Learning Objectives:** Document and practice the first administration topics covered in this chapter.
- **Key Concepts:** Add the specific course concepts here after reviewing the lesson materials; likely administration foundations should not be treated as confirmed course content until documented.
- **Commands Reference:** Record only commands exercised in the chapter, with purpose, required arguments, and safe example inputs.
- **Hands-on Practice:** Add the lesson steps and use a lab environment for any actions that change managed systems.
- **Expected vs. Actual Results:** Capture command output, changed/ok/failed task counts, and the resulting state of test hosts.
- **Troubleshooting:** Record the exact symptom, likely cause, diagnostic steps, and verified resolution for each issue.
- **Key Takeaways:** Summarize the administration skills demonstrated by the actual chapter exercises.

### 05 — Ansible Administration II

- **Learning Objectives:** Document and practice the administration topics in the second chapter of the course sequence.
- **Key Concepts:** Add verified concepts from the lessons; avoid assuming the chapter's exact scope from its title alone.
- **Commands Reference:** Include the commands and playbook snippets used, with notes about their scope and effects.
- **Hands-on Practice:** Record the exercise prerequisites, target hosts, steps, and cleanup actions.
- **Expected vs. Actual Results:** Compare intended state with observed state and note any platform-specific differences.
- **Troubleshooting:** Record inventory, authentication, privilege escalation, module, and YAML problems only where they apply to the exercise.
- **Key Takeaways:** Note what became reusable or repeatable and what should be validated before running against other hosts.

### 06 — Ansible Administration III

- **Learning Objectives:** Document and practice the later administration topics in the course sequence.
- **Key Concepts:** Add the actual lesson concepts and explain how they connect to the earlier chapters.
- **Commands Reference:** Add verified commands and explain options that affect target selection, execution, or system state.
- **Hands-on Practice:** Record the lab workflow, expected prerequisites, and how to confirm or reverse the changes where appropriate.
- **Expected vs. Actual Results:** Save actual run output and validation results rather than reporting expected behavior as an observed result.
- **Troubleshooting:** Keep concise, reproducible problem/solution notes for issues encountered in the chapter.
- **Key Takeaways:** Summarize the capabilities demonstrated and any operational safeguards learned.

## Commands and Safety Notes

- Prefer testing playbooks against disposable or explicitly authorized lab hosts before using them elsewhere.
- Review the inventory and target pattern before execution; a valid playbook can still affect the wrong hosts.
- Use check mode and diffs where supported, but verify the module's behavior because not every module fully supports them.
- Keep credentials and secrets out of committed playbooks and inventory files. Use an appropriate secret-management mechanism for real credentials.
- Record the Ansible version and relevant platform details when documenting results.

## Repository Structure

```text
automation-with-ansible/
├── README.md
├── 1-introduction-to-ansible/
├── 2-fundamental-to-ansible/
├── 3-installing-ansible/
├── 4-ansible-adminstration-I/
├── 5-ansible-adminstration-II/
├── 6-ansible-adminstration-III/
└── images/
```

> Chapter directory spelling is kept as it currently exists in the repository.

## Documentation Approach

Where relevant, each chapter or lab can include:

- **Learning Objectives:** What the lesson is intended to teach.
- **Key Concepts:** Important terms and explanations.
- **Commands Reference:** Verified commands and examples.
- **Hands-on Practice:** Prerequisites and implementation steps.
- **Expected vs. Actual Results:** Intended outcome compared with observed results.
- **Troubleshooting:** Symptoms, causes, diagnostics, and verified fixes.
- **Key Takeaways:** What the exercise demonstrated.

## References

- [Ansible Documentation](https://docs.ansible.com/)
- [Ansible Community Documentation](https://docs.ansible.com/ansible/latest/)
- [Ansible Galaxy](https://galaxy.ansible.com/)

---

**Note:** This repository is a personal learning journal. Progress and practical results should reflect work actually completed in the learning environment.
