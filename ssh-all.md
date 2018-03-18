# Usage examples for [ssh-all](https://github.com/froonix/misc-stuff/blob/master/scripts/ssh-all)

```bash
ssh-all 'bash -c "export DEBIAN_FRONTEND=noninteractive; apt-get -q update && apt-get -q -y dist-upgrade && apt-get -q -y autoremove && apt-get -q autoclean"'
```