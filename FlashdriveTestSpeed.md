write

`dd if=/dev/zero of=./largefile bs=64k count=1000`

clean memory is obligatory!!!

`sync && echo 3 > /proc/sys/vm/drop_caches`

read

`dd if=./largefile of=/dev/null bs=8k`