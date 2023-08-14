Welcome to the RNA_workshop wiki!

### Before the workshop begins, please check out:

[Getting started with UTIA Computing Resources](https://github.com/statonlab/CLI_workshop/wiki/Getting-started-with-UTIA-Computing-Resources)

### Agenda

- [[Day 1]] - Monday, August 14
- [[Day 2]] - Tuesday, August 15
- [[Day 3]] - Wednesday, August 16
- [[Day 4]] - Thursday, August 17
- [[Day 5]] - Friday, August 18

To connect to the Sphinx server (while connected to eduroam wifi or connected to UTK VPN):
```
ssh <your_netid>@sphinx.ag.utk.edu
```

The directory we are using on sphinx:
```
/pickett_shared/teaching/RNASeq_workshop
```

Add this to the end of your .bashrc profile (in home directory):
```
# User specific environment and startup programs

export SPACK_ROOT=/pickett_shared/spack
PATH=$PATH:$HOME/bin:$SPACK_ROOT/bin
. $SPACK_ROOT/share/spack/setup-env.sh
```
