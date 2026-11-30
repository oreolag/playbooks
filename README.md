<p align="right">
<a href="https://github.com/oreolag/cli/tree/main">CLI</a>
</p>

<h1 align="center">
  Playbooks
</h1>

<!-- docs:playbooks_readme_intro:start -->
```playbooks``` is the community playbook repository for [Oreol CLI](https://github.com/oreolag/cli/tree/main)-based clusters. Each playbook provides reproducible automation for preparing cluster resources to run accelerated applications, helping developers program FPGAs, configure network interfaces, and apply application-specific settings across heterogeneous hardware.

Using ```odev``` GitHub integration, developers can share playbooks with the community and contribute to an open ecosystem of reusable automation for modern accelerated computing platforms.
<!-- docs:playbooks_readme_intro:end -->

<!-- docs:playbooks_readme_first_playbook:start -->
## Creating Your First Playbook
Create a playbook to automate the configuration your application needs, such as programming an FPGA, configuring network interfaces, or preparing remote hosts.

```bash
odev create playbook --name my_first_playbook
```

On first use, `odev` asks permission to fork `oreolag/playbooks` into your GitHub account, or reuses your existing fork. If you haven’t authenticated with GitHub CLI, run `gh auth login` first. The new playbook is ready to run out of the box with:

```bash
odev run playbook --name my_first_playbook
```
<!-- docs:playbooks_readme_first_playbook:end -->