To provision staging or production environments is necessary to clone the repository [katuma_secrets](https://github.com/coopdevs/katuma_secrets) repo that allows to use the secret vars.

To execute run:

`ansible-playbook playbooks/provision.yml --limit=es-prod -e '@../katuma_secrets/production.yml' --ask-vault-pass`

Make sure that the environment used in a limit option is the same as the one used in the `--extra_vars` (`-e`).