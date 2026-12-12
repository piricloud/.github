<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/piricloud/.github/main/banner-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/piricloud/.github/main/banner-light.png">
  <img alt="$ piri — Talk to your cloud. OpenStack and Ceph on hardware you own." src="https://raw.githubusercontent.com/piricloud/.github/main/banner-dark.png" width="100%">
</picture>

**piri.cloud** deploys and operates OpenStack and Ceph on hardware you own. You work with **piri** day to day. piri is our operations agent, and it runs inside your cloud. You can ask it anything about your OpenStack and Ceph. It reads the live state, shows what it read, and proposes the fix. Nothing changes until a person approves it. Our engineers stand behind it, and your logs and configuration never leave your premises.

```console
$ piri why is ceph HEALTH_WARN?
osd.12 has slow ops on stor-03.
Fix is ready. Approve? [y/N]
```

### In this organization

- **[ansible-collection-toolbox](https://github.com/piricloud/ansible-collection-toolbox)**: the `piricloud.toolbox` Ansible collection, with host and Ceph baselines for Kolla-Ansible and cephadm.
- **Working forks** of the upstream projects we build with, among them [kolla](https://github.com/piricloud/kolla), [kolla-ansible](https://github.com/piricloud/kolla-ansible), [ansible-collection-kolla](https://github.com/piricloud/ansible-collection-kolla) and [octavia](https://github.com/piricloud/octavia).

### Links

[piri.cloud](https://piri.cloud) · [LinkedIn](https://www.linkedin.com/company/piricloud) · [hi@piri.cloud](mailto:hi@piri.cloud)

<sub>OpenStack® and Ceph® are trademarks of their respective owners. piri.cloud is not affiliated with or endorsed by the OpenInfra Foundation or the Ceph Foundation.</sub>
