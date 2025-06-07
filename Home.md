Welcome to the Vault2Env wiki!

! In initial stages of development

This simple program is used to pull secrets of a could key vault (Azure at the moment) and inject them into the local environment.

Directions:

Need to have the az cli installed and logged in

.\bin\Debug\net8.0\KeyVaultDemo8.exe  

Roadmap:

Short term:
- add `KeyVaultDemo8 help` command
- be able to set the secret you need
- be able to set the keyvault in use
- be able to pull the url of the keyvault that is presently set.
- be able to use a vault config file that automatically sets the keyvault, so you don't have to set it in the command line
- be able to use a secret config file that automatically oulls a set of secrets

Long Term:
- Add AWS
- Add GCP
