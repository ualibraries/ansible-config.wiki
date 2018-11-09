# Advancing the Baseline

For each of our target deployment platforms (Centos 7, Ubuntu 16, etc.) we maintain a set of versioned "baseline" virtual machine templates in vSphere, with date-based names of the form "centos7-baseline-2018-1105-1", i.e. "the first version of the CentOS 7 baseline as of 11/5/2018." These baselines represent application of the "_common" role to an otherwise vanilla host. Over time, we will "advance the baseline", e.g. we will add additional configuration management directives to the "_common" role as we drive out standard security practices, common software deployments, etc.

The standard process to advance the baseline is as follows:

* Start with the most recent baseline virtual machine templates.
* Create new virtual machines from the templates, dropping the sequential identifier, e.g. create "centos7-baseline" from "centos7-baseline-3", and "ubuntu16-baseline" from "ubuntu16-baseline-3".
* Apply the updated version of the "_common" role to the newly-created baseline virtual machines to bring them up to date, using "ansible-playbook", e.g.

        % ansible-playbook site_baseline.yml --ask-vault-pass --inventory _support --limit baseline

* Once the "_common" role has been applied successfully, halt the baseline virtual machines.
* Rename the halted virtual machines to include the next-sequential identifier, e.g. if you started from "centos7-baseline-3", rename the new VM to "centos7-baseline-4".
* Convert the renamed virtual machines to virtual machine templates.

# Deploying Services

All service provisioning should start with cloning of one of the baseline templates.

(More here ... -mgs)
