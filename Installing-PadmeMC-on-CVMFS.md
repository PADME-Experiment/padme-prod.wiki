1) Compile the desired version of PadmeRoot and PadmeMC on an AlmaLinux 9 node. N.B. If you also want to install the CentOS 7 version of the code (why?), just replace `alma9` with `centos7` in the following instructions.

2) Create the directory structure for the package. Use version identifier as the top directory name (here `test20191014`)

```
[leonardi@padmeui PadmeReco]$ mkdir test20191014
[leonardi@padmeui PadmeReco]$ cd test20191014
[leonardi@padmeui test20191014]$ mkdir config gdml alma9
[leonardi@padmeui test20191014]$ mkdir alma9/bin alma9/lib alma9/include
```

3) Copy all needed libraries, includes, and the `PADMEMC` binary to the `lib`, `include`, and `bin` directories, respectively

```
[leonardi@padmeui test20191014]$ cp /home/leonardi/padme-fw/PadmeMC/bin/Linux-g++/PADMEMC alma9/bin/
[leonardi@padmeui test20191014]$ cp /home/leonardi/padme-fw/PadmeMC/tmp/Linux-g++/PADMEMC/lib*.so alma9/lib/
[leonardi@padmeui test20191014]$ cp /home/leonardi/padme-fw/PadmeRoot/lib/libPadmeRoot.so alma9/lib/
[leonardi@padmeui test20191014]$ cp /home/leonardi/padme-fw/PadmeRoot/lib/PersistencyDict_rdict.pcm alma9/lib/
[leonardi@padmeui test20191014]$ cp /home/leonardi/padme-fw/PadmeRoot/include/* alma9/include/
```

4) Copy the GDML files with the Vacuum Chamber geometry to the `gdml` directory

```
[leonardi@padmeui test20191014]$ cp -r /home/leonardi/padme-fw/PadmeMC/gdml/* gdml/
```

5) Copy the job configuration script from the padme-prod package to the `config` directory

```
[leonardi@padmeui test20191014]$ cp /home/leonardi/prod/padme-prod/cfg/padme-configure.sh.template config/padme-configure.sh
```

N.B. the template script might need modifications if the version of the gcc/root/geant4 packages changes

Also, if your MonteCarlo needs any kinematics files, include them in the `config` directory

6) Prepare the tar ball which will be installed on cvmfs

```
[leonardi@padmeui test20191014]$ cd ..
[leonardi@padmeui PadmeMC]$ tar -czvf test20191014.tar.gz test20191014
```

7) Copy the tar ball to bastion.cnaf.infn.it at CNAF. We copy the tar ball to the `/tmp` directory as the default size of the bastion home directory is very small.

```
[leonardi@padmeui PadmeReco]$ scp test20191014.tar.gz leonardi@bastion.cnaf.infn.it:/tmp/test20191014.tar.gz
```

8) Log on the CVMFS server node via bastion

```
[leonardi@padmeui PadmeReco]$ ssh -Y -l leonardi bastion.cnaf.infn.it
[leonardi@bastion ~]$ ssh -Y cvmfs-padme.cnaf.infn.it
```

9) Initiate the CVMFS transaction to install the package

```
[leonardi@cvmfs-padme ~]$ sudo cvmfs_server transaction
```

10) Using the special `padme` account, recover the tar ball from bastion and install it in `/cvmfs/padme.infn.it/PadmeMC`

```
[leonardi@cvmfs-padme ~]$ sudo su - padme
[padme@cvmfs-padme ~]$ scp leonardi@bastion:/tmp/test20191014.tar.gz .
[padme@cvmfs-padme ~]$ cd /cvmfs/padme.infn.it/PadmeMC
[padme@cvmfs-padme PadmeMC]$ tar -xzvf /home/padme/test20191014.tar.gz
[padme@cvmfs-padme PadmeMC]$ exit
```

11) Finalize the CVMFS transaction

```
[leonardi@cvmfs-padme ~]$ sudo cvmfs_server publish
```

12) All is done: you can logout from CNAF

```
[leonardi@cvmfs-padme ~]$ exit
[leonardi@bastion ~]$ exit
```

13) After a few minutes check if package is visible on cvmfs

```
[leonardi@padmeui PadmeMC]$ ls -l /cvmfs/padme.infn.it/PadmeMC/test20191014
```
