Here's a quick script that can be used to generate the host keyset for a Unix host, derived from the RPM installation scripting from RHEL7:

    #!/bin/bash
    
    KEYGEN=/usr/bin/ssh-keygen
    CHMOD=/bin/chmod
    OUTDIR=.

    for t in dsa rsa ecdsa ed25519
    do
        ${KEYGEN} -q -t ${t} -f ${OUTDIR}/ssh_host_${t}_key -C '' -N ''
        ${KEYGEN} -l -E md5 -f ${OUTDIR}/ssh_host_${t}_key.pub
        ${CHMOD} 0400 ${OUTDIR}/ssh_host_${t}_key
        ${CHMOD} 0444 ${OUTDIR}/ssh_host_${t}_key.pub
    done
    
    exit 0

Adjust the parameters at the top of the script to fit your OpenSSH installation.

Host keys should wind up in the host variables files in the Ansible configuration, with private key values on the vaulted side; look at existing host variables file examples to follow.

For now, we're not storing host keys in the campus Stache instance: the values set in the Ansible configuration files are the canon values.
