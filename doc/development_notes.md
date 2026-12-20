
Ansible galaxy init command:

```
$ ansible-galaxy init adrianjuhl.visual_studio_code
```

Ansible galaxy role deployment command:

```
ansible-galaxy role import --role-name="$(yq '.galaxy_info.role_name' meta/main.yml)" adrianjuhl "$(basename "$(git remote get-url origin)" ".git")"
```


TODO:
On 'apt upgrade' on Ubuntu, there was a prompt to install the microsoft signing key',
the result of which was the additional file at /usr/share/keyrings/microsoft.gpg, even though the /etc/apt/sources.list.d/visual-studio-code.sources file was created with signed_by of "https://packages.microsoft.com/keys/microsoft.asc" which result in the visual-studio-code.sources file having Signed-By: /etc/apt/keyrings/visual-studio-code.asc.
To investigate:
  - can vscode update without the adding of /usr/share/keyrings/microsoft.gpg
  - should the ansible role also install/manage /usr/share/keyrings/microsoft.gpg to eliminate this prompt
