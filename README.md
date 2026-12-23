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

The summaries below are a guide to the chapter folders, based on their names is available on [Topic Guides](./topic-guides/README.md). Add the course-specific material, commands, actual outputs, and troubleshooting findings to each chapter as the work is completed.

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
