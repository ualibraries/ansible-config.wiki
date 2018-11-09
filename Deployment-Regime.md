# Advancing the Baseline

For each of our target deployment platforms (Centos 7, Ubuntu 16, etc.) we maintain a set of versioned "baseline" virtual machine templates in vSphere, with date-based names of the form "centos7-baseline-2018-1105-1", i.e. "the first version of the CentOS 7 baseline as of 11/5/2018." These baselines represent application of the "_<role>" roles to an otherwise vanilla host. Over time, we will "advance the baseline", e.g. we will add additional configuration management directives to the "_<role>" set of roles as we drive out standard security practices, common software deployments, etc.

The standard process to advance the baseline is as follows:

* Start with the most recent baseline virtual machine templates.
* Create new virtual machines from the templates, dropping the sequential identifier, e.g. create "centos7-baseline" from "centos7-baseline-2018-1101-1", and "ubuntu16-baseline" from "ubuntu16-baseline-2018-1101-1".
* Apply the updated version of the "_<role>" roles to the newly-created baseline virtual machines to bring them up to date, using "ansible-playbook", e.g.

        % ansible-playbook site_baseline.yml --ask-vault-pass \
                                             --inventory _support \
                                             --limit baseline

* Once the updated roles has been applied successfully, halt the baseline virtual machines using "shutdown -h now" or something similar.
* Use the "Clone to Template" action in vCenter to clone the halted baseline VMs to virtual machine templates. Name them accordingly, adding the date specifiers, e.g. "centos7-baseline-2018-1105-1" etc.
* Delete the halted virtual machines.

# Deploying Services

All service provisioning should start with cloning of one of the baseline templates.

(More here ... -mgs)
