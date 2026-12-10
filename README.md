# ansible-role-nvidia-driver

An Ansible role to install the NVIDIA driver from the NVIDIA CUDA repositories.

## Requirements

In the process of installing the NVIDIA driver, this role will reboot the nodes where it runs.
Because of this, we strongly recommend that you run `ansible-playbook` from a separate node than the GPU nodes where you are installing the driver.

If you attempt to run Ansible on the same node where you are installing the driver, this role will either:

* Refuse to proceed with an error like `Running reboot with local connection would reboot the control node` (if running with the `local` connection)
* Reboot the node you're running on, interrupting the playbook execution! (if running the an `ssh` connection against localhost)

## Installing

This role can be installed using [Ansible Galaxy](https://galaxy.ansible.com/nvidia/nvidia_driver):

```
$ ansible-galaxy install nvidia.nvidia_driver
```

## Role variables


| Variable                            | Default value                   | Description                                                                                                           |
|-------------------------------------|---------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| `nvidia_driver_package_state`       | `"present"`                     | Package state for NVIDIA driver packages                                                                              |
| `nvidia_driver_package_version`     | `""`                            | Package version to install. Note that this should match the actual version of the deb or RPM package to be installed. |
| `nvidia_driver_persistence_mode_on` | `yes`                           | Whether to enable persistence mode (boolean)                                                                          |
| `nvidia_driver_skip_reboot`         | `no`                            | Whether to skip rebooting the node during the install                                                                 |
| `nvidia_driver_module_file`         | `"/etc/modprobe.d/nvidia.conf"` | Filename to use for NVIDIA driver parameters                                                                          |
| `nvidia_driver_module_params`       | `""`                            | Parameters to pass to the NVIDIA driver                                                                               |
| `nvidia_driver_branch`              | `"580"`                         | Default driver branch to install                                                                                      |

### Red Hat specific variables


| Variable                               | Default value                                                                                                     | Description                       |
|----------------------------------------|-------------------------------------------------------------------------------------------------------------------|-----------------------------------|
| `epel_package`                         | `"https://dl.fedoraproject.org/pub/epel/epel-release-latest-{{ ansible_facts['distribution_major_version'] }}.noarch.rpm"` | Package to install to enable EPEL |
| `nvidia_driver_rhel_cuda_repo_baseurl` | `"https://developer.download.nvidia.com/compute/cuda/repos/{{ _rhel_repo_dir }}/"`                                | Base URL to use for CUDA repo     |
| `nvidia_driver_rhel_cuda_repo_gpgkey`  | `"https://developer.download.nvidia.com/compute/cuda/repos/{{ _rhel_repo_dir }}/D42D0685.pub"`                    | GPG key for the CUDA repo         |
| `nvidia_driver_rhel_branch`            | `"{{ nvidia_driver_branch }}"`                                                                                    | Driver branch on Red Hat family hosts |
| `nvidia_driver_ensure_kernel_modules`  | `yes`                                                                                                              | Reconcile `kernel-modules` with the kernel-core dkms staged as newest (EL9+) |

### Ubuntu specific variables

For Ubuntu installs, you have the choice of installing from the Canonical repositories and the NVIDIA CUDA repositories.

By default, the Canonical repositories will be used, and the driver installed will be the headless server driver.

| Variable                                      | Default value                                                                      | Description                                          |
|-----------------------------------------------|------------------------------------------------------------------------------------|------------------------------------------------------|
| `nvidia_driver_ubuntu_branch`                 | `"{{ nvidia_driver_branch }}"`                                                     | Driver branch on Ubuntu hosts                        |
| `nvidia_driver_ubuntu_install_from_cuda_repo` | `no`                                                                               | Flag whether to use the CUDA repo                    |
| `nvidia_driver_ubuntu_cuda_repo_baseurl`      | `"https://developer.download.nvidia.com/compute/cuda/repos/{{ _ubuntu_repo_dir }}"` | Base URL to use for CUDA repo                       |
| `nvidia_driver_ubuntu_cuda_package`           | `"cuda-drivers-{{ nvidia_driver_ubuntu_branch }}"`                                  | Package name to install from CUDA repo              |
| `nvidia_driver_ubuntu_packages_suffix`        | `"-server"`                                                                        | The suffix added to the apt packages when installing |

On Ubuntu, the driver branch is part of the package name. If
`nvidia_driver_package_version` pins a version from an older branch, also set
`nvidia_driver_ubuntu_branch` (or `nvidia_driver_branch`) to that matching
branch. A version-only pin otherwise combines the new default package name with
an incompatible older version.

### Debian specific variables

On Debian 12 and 13 the role installs the compute-only driver, without the desktop
components, from the NVIDIA CUDA repository. It adds the CUDA keyring and installs
`nvidia-driver-pinning-<branch>`, which holds all driver packages to the branch.

NVIDIA publishes branches 545 to 620 for Debian 12 and 590 onwards for Debian 13, so on
Debian 13 set `nvidia_driver_debian_branch` (or `nvidia_driver_branch`) to one of those:
the role fails early otherwise. Branch 580 is the last one supporting Maxwell, Pascal
and Volta GPUs, so these need Debian 12. They also do not support the open kernel
modules, so you must set `nvidia_driver_debian_open_kernel_modules` to `false`.

|                   Variable                    |                                    Default value                                    |                              Description                               |
| --------------------------------------------- | ----------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `nvidia_driver_debian_branch`                 | `"{{ nvidia_driver_branch }}"`                                                      | Driver branch on Debian hosts                                          |
| `nvidia_driver_debian_open_kernel_modules`    | `true`                                                                              | Install the open kernel modules; `false` installs the proprietary ones |
| `nvidia_driver_debian_install_kernel_headers` | `true`                                                                              | Install the running kernel's headers, which DKMS builds against        |
| `nvidia_driver_debian_cuda_repo_baseurl`      | `"https://developer.download.nvidia.com/compute/cuda/repos/{{ _debian_repo_dir }}"` | Base URL to use for CUDA repo                                          |

On Debian, `nvidia_driver_package_version` is the full version of the driver package,
such as `580.105.08-1`, and must start with `nvidia_driver_debian_branch`. Changing
`nvidia_driver_debian_branch` moves an installed driver to the new branch.

### SUSE specific variables

On SLES 16, SLES for NVIDIA 16.1 and openSUSE Leap 16 the role installs SUSE's
signed open kernel module package for the running kernel flavour and the driver
user space from the NVIDIA CUDA repository, at the same version as the module.
The kernel module package, or with DKMS the kernel headers, come from the SLES
repositories, so SLES must be registered with the SUSE Customer Center or get
those repositories from SUSE Multi-Linux Manager or a mirror. The role fails
early if the kernel module package for the requested branch is not available.

| Variable                               | Default value                                                                         | Description                                                       |
|----------------------------------------|---------------------------------------------------------------------------------------|-------------------------------------------------------------------|
| `nvidia_driver_suse_branch`            | `"615"`                                                                               | Driver branch on SUSE hosts (does not follow `nvidia_driver_branch`) |
| `nvidia_driver_suse_signed_kmp`        | `true`                                                                                | Install SUSE's signed kernel module; `false` installs NVIDIA's DKMS package |
| `nvidia_driver_suse_kernel_flavor`     | `"{{ ansible_facts['kernel'].split('-') \| last }}"`                                  | Kernel flavour to install the driver for: `default`, `64kb` or `nvidia64kb` |
| `nvidia_driver_suse_cuda_repo_baseurl` | `"https://developer.download.nvidia.com/compute/cuda/repos/{{ _suse_repo_dir }}/"`    | Base URL to use for CUDA repo                                     |
| `nvidia_driver_suse_cuda_repo_gpgkey`  | `"https://developer.download.nvidia.com/compute/cuda/repos/{{ _suse_repo_dir }}/3A8B5622.pub"` | GPG key for the CUDA repo                                |

On SUSE, `nvidia_driver_package_version` is the full version of the kernel
module package, for the signed module including its `_k<kernel>` suffix; the
user space is installed at the matching driver version.

The role does not move an installed driver to an older version. Remove it first
with `nvidia_driver_package_state: absent`, then install the older version.

With `nvidia_driver_suse_signed_kmp: false` the role installs the kernel headers
for the running kernel, so they must still be in the repositories; otherwise
update the kernel and reboot first. With Secure Boot enabled, the DKMS module is
signed with a local key that must be enrolled with `mokutil` at the console. On
SLES 16.1 the 615 branch does not currently build through DKMS against the 16.1
kernel; keep `nvidia_driver_suse_signed_kmp: true` there. The `nvidia64kb`
kernel is supported with the signed module only, not with DKMS and not where
`transactional-update` is installed.

## Example playbook

```
- hosts: gpu_nodes
  roles:
  - nvidia.nvidia_driver
```

## Ansible collection dependency

This role uses modules from the `community.general` collection, which is not
part of `ansible-core`. When installing the role from Galaxy, install the
collection explicitly:

```
ansible-galaxy collection install community.general
```

For a source checkout, `ansible-galaxy collection install -r requirements.yml`
installs the declared collection dependencies.

## Supported distributions

Currently exercised by Molecule's container CI:

* Ubuntu 22.04 LTS
* Ubuntu 24.04 LTS
* Debian 12
* Debian 13
* Rocky Linux 8
* Rocky Linux 9
* openSUSE Leap 16.0

SLES 16.0 and 16.1 use the same SUSE role path and NVIDIA repository as the
openSUSE Leap scenario, but SLES itself is not directly exercised in CI. SLES
for NVIDIA 16.1 uses the same SUSE role path with NVIDIA's aarch64 (`sbsa`)
repository.

Red Hat Enterprise Linux 8 and 9 use the same Red Hat-family role path and
NVIDIA repositories as the Rocky Linux scenarios, but RHEL itself is not
directly exercised in CI.

NVIDIA DGX OS 6 and DGX OS 7 are based on Ubuntu 22.04 and Ubuntu 24.04
respectively. They share the Ubuntu role paths, but DGX OS and physical DGX
hardware are not directly exercised in CI.

The role retains legacy code paths for the following. They are not exercised
in CI and receive best-effort, community support; users should verify
repository and driver availability for their target release.

* NVIDIA DGX OS 4 / DGX OS 5
* Ubuntu 18.04 LTS / Ubuntu 20.04 LTS
* CentOS 7 / Red Hat Enterprise Linux 7
* CentOS 8
