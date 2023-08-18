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
