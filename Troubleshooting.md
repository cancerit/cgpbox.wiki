Guidance here assumes you used the path structures described in `README.md`

# My docker job was killed after several hours
The first thing to do if your cgpbox execution started but failed after processing for several hours is to investigate the reason.

First check the general stdout/stderr of the docker instance found in `~/run.out` and `~/run.err`.  The last lines will be most likely to give you information.

Assuming that the comparative steps has been started you can run the following command to identify any job that failed with a non-zero exit status.

```
grep -lF 'Command exited with non-zero status' $MOUNT_POINT/output/*_vs_*/*/tmp*/logs/*
```

Here is an example of a failure from processing of the DREAM challenge synthetic dataset 4:

```
$ grep -lF 'Command exited with non-zero status' $MOUNT_POINT/output/*_vs_*/*/tmp*/logs/*
/datastore/output/synthetic.challenge.set4.tumour_vs_synthetic.challenge.set4.normal/pindel/tmpPindel/logs/Sanger_CGP_Pindel_Implement_pindel.16.err

$ cat /datastore/output/synthetic.challenge.set4.tumour_vs_synthetic.challenge.set4.normal/pindel/tmpPindel/logs/Sanger_CGP_Pindel_Implement_pindel.16.err
+ /opt/wtsi-cgp/bin/samtools faidx /datastore/2.0.0/reference_files/genome.fa 3
+ /opt/wtsi-cgp/bin/filter_pindel_reads /datastore/output/synthetic.challenge.set4.tumour_vs_synthetic.challenge.set4.normal/pindel/tmpPindel/refs/3.fa 3 /datastore/output/synthetic.challenge.set4.tumour_vs_synthetic.challenge.set4.normal/pindel/tmpPindel/filter/3 /datastore/output/synthetic.challenge.set4.tumour_vs_synthetic.challenge.set4.normal/pindel/tmpPindel/synthetic_challenge_set4_tumour/3.txt /datastore/output/synthetic.challenge.set4.tumour_vs_synthetic.challenge.set4.normal/pindel/tmpPindel/synthetic_challenge_set4_normal/3.txt
+ /opt/wtsi-cgp/bin/pindel /datastore/output/synthetic.challenge.set4.tumour_vs_synthetic.challenge.set4.normal/pindel/tmpPindel/refs/3.fa /datastore/output/synthetic.challenge.set4.tumour_vs_synthetic.challenge.set4.normal/pindel/tmpPindel/filter/3 /datastore/output/synthetic.challenge.set4.tumour_vs_synthetic.challenge.set4.normal/pindel/tmpPindel/pout 3 /datastore/output/synthetic.challenge.set4.tumour_vs_synthetic.challenge.set4.normal/pindel/tmpPindel/pindel_db_1wuq 5
/datastore/output/synthetic.challenge.set4.tumour_vs_synthetic.challenge.set4.normal/pindel/tmpPindel/logs/Sanger_CGP_Pindel_Implement_pindel.16.sh: line 5:  2871 Killed                  /opt/wtsi-cgp/bin/pindel /datastore/output/synthetic.challenge.set4.tumour_vs_synthetic.challenge.set4.normal/pindel/tmpPindel/refs/3.fa /datastore/output/synthetic.challenge.set4.tumour_vs_synthetic.challenge.set4.normal/pindel/tmpPindel/filter/3 /datastore/output/synthetic.challenge.set4.tumour_vs_synthetic.challenge.set4.normal/pindel/tmpPindel/pout 3 /datastore/output/synthetic.challenge.set4.tumour_vs_synthetic.challenge.set4.normal/pindel/tmpPindel/pindel_db_1wuq 5
Command exited with non-zero status 137
1771.01user 7.94system 30:13.87elapsed 98%CPU (0avgtext+0avgdata 3134364maxresident)k
4088432inputs+1565032outputs (26major+845592minor)pagefaults 0swaps
```

Each line of the file preceded with `+` is a command that executed followed by any output from the relevant io-stream (in this case stderr, not an `*.err` file).  The last 3 lines are output from [gnutime](http://man7.org/linux/man-pages/man1/time.1.html).  It can be seen that an exit code of 137 has been given.  A quick use of Google shows that this is likely due to a sigkill for `Out Of Memory`.

This can be verified by examining `/var/log/kern.log` on an ubuntu system relative to the timestamp of the log file:

```
$ grep -lF 'Command exited with non-zero status' $MOUNT_POINT/output/*_vs_*/*/tmp*/logs/* | xargs ls -l
-rw-r--r-- 1 ubuntu ubuntu 1960 Aug 22 13:59 /.../Sanger_CGP_Pindel_Implement_pindel.16.err

$ grep -F 'Kill' /var/log/kern.log | grep -F '13:59'
Aug 22 13:59:39 kr2-cgpbox kernel: [271869.131585] Out of memory: Kill process 6735 (pindel) score 191 or sacrifice child
Aug 22 13:59:39 kr2-cgpbox kernel: [271869.132509] Killed process 6735 (pindel) total-vm:3494968kB, anon-rss:3133280kB, file-rss:0kB
```

To resolve this you will need to either reduce the number of cores or increase the RAM/core on the instance to complete analysis.