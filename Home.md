Welcome to the notostraca_genomics wiki!

while read line; do if grep -wvE "[0-9]{3}"; then echo $line; fi; done < gene_families_raw.lst > gene_families_less100.lst

while read line; do a=$(echo $line | grep -wo "0" | wc -c); if [[ $a -le 24 ]]; then echo $line > gene_families_less100_over2otus.lst; fi; done < gene_families_less100.lst

while read line; do echo -e "NA\t$line" >> gene_families_less100_over2otus.ref.lst; done < gene_families_less100_over2otus.lst



* CAFE comands:



---
``
#!cafe
load -i gene_families_def.lst -t 4 -l one_rate_log     
tree ((afra:4331790,(((dmag:1536990,dpul:1536990):1509990,etex:3046980):572184,(((lapu:165772,(lart:84180.7,lcou:84180.7):81591.1):36887.3,lubb:202659):878826,(((tcan:4.26201,tusa:4.26201):34740.3,tita:34744.6):534202,tlon:568947):512538):2537680):712632):119484,(ocin:3951520,tcas:3951520):499748);
lambda -s -t  ((1,(((1,1)1,1)1,(((1,(1,1)1)1,1)1,(((1,1)1,1)1,1)1)1)1)1,(1,1)1);
report one_rate_report
``


---
* Extract just gene fams expansion relative to branch 15:

``
cat one_rate_report.out_fams.txt | grep "<16>" | sed 's/,/\n/g' | grep "-" | sed -e 's/\[[^][]*\]//g'
``