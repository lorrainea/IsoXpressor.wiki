**IsoXpressor outputs 4 csv files.**

## reads.csv

This csv file contains details of the isochore, including its class, GC level start position, end position within the chromosome and its size as well as containing the number of reads found within each isochore for each read file. A subset of the results for macaca mulatta described in [Input Files](https://github.com/lorrainea/IsoXpressor/wiki/Input-Files) will look like the following:

|Chromosome   |Isochore Class|GC Level|Isochore Start|Isochore End|Isochore Size|SRR2|SRR1|SRR3|SRR5|SRR4|
|-------------|--------------|--------|--------------|------------|-------------|----|----|----|----|----|
|10|H2|47.412354|1|2396|2396|13|5|21|1|0|
|10|H2|50.9385|673437|873436|200000|725|1007|808|3128|2102|
|10|H3|56.118857|873437|1573436|700000|6666|16489|19444|17242|38205|
|16|H1|45.12|55643869|55943868|300000|3614|2689|11591|828|2345|
|16|L1|36.077312|42543869|44143868|1600000|7179|1005|1291|129|148|
|16|L2|37.693714|44143869|44843868|700000|209|192|137|20|26|

Isochores are split into 5 classes (**H1,H2,H3,L1,L2**) where (**H1, H2, H3**) are **GC-rich** (have a high GC level) and (**L1,L2**) are **GC-poor**.

## avg_exp.csv
This csv file contains details of the isochore, including its class, GC level start position, end position within the chromosome and its size as well as the average normalized RPKM or TPM score for each read count. A subset of the results for macaca mulatta described in [Input Files](https://github.com/lorrainea/IsoXpressor/wiki/Input-Files) which correspond to the table above will look like the following:

### TPM

|Chromosome|Isochore Class|GC Level|Isochore Start|Isochore End|Isochore Size|condition 1|condition 2|condition 3|condition 4|condition 5|
|----------|--------------|--------|--------------|------------|-------------|-----------|-----------|----------|----------|--------------|
10|H2|47.412354|1|2396|2396|38.6506418814|118.194284558|170.951394399|0|10.3398330843|
10|H2|50.9385|673437|873436|200000|93.2551865134|78.9674198869|78.7991497884|236.304965812|387.469114694|
10|H3|56.118857|873437|1573436|700000|436.284514235|207.447023041|541.785950667|1227.13486732|610.224924694|
16|H1|45.12|55643869|55943868|300000|166.013370761|262.425982043|753.598139601|175.748539432|68.3769025931|
16|L1|36.077312|42543869|44143868|1600000|11.6337465797|97.7426047186|15.7378871251|2.07975350501|1.99742310564|
16|L2|37.693714|44143869|44843868|700000|5.08015202456|6.50411458379|3.81735626627|0.835113376528|0.70783543057|

### RPKM

|Chromosome|Isochore Class|GC Level|Isochore Start|Isochore End|Isochore Size|condition 1|condition 2|condition 3|condition 4|condition 5|
|----------|--------------|--------|--------------|------------|-------------|-----------|-----------|----------|----------|--------------|
10|H2|47.412354|1|2396|2396|6.36138743048E-05|0.000196601692809|0.000277139194686|0|1.51868160135E-05|
10|H2|50.9385|673437|873436|200000|0.000153485774734|0.000131352615607|0.000127745860109|0.000363618284942|0.000569102238671|
10|H3|56.118857|873437|1573436|700000|0.000718066942713|0.000345062674143|0.000878320545956|0.00188827464676|0.000896278845376|
16|H1|45.12|55643869|55943868|300000|0.000273236178921|0.000436513427867|0.00122170153839|0.000270436053977|0.000100429806824|
16|L1|36.077312|42543869|44143868|1600000|1.91476171311E-05|0.000162582832318|2.55135992266E-05|3.20025607584E-06|2.93375115044E-06|
16|L2|37.693714|44143869|44843868|700000|8.36126223548E-06|1.08187967141E-05|6.18853707036E-06|1.28504491076E-06|1.03964603338E-06|

**Conditions 1-5 correspond to the 5 read files that were input, if each condition corresponded to more than 1 read file, this average score would be over all the read files in a certain condition.**

## avg_exp_chromosome.csv
This csv file contains the average normalized RPKM or TPM score for each chromosome. A subset of the results for macaca mulatta described in [Input Files](https://github.com/lorrainea/IsoXpressor/wiki/Input-Files) will look like the following:

### TPM
Chromosome|Condition 1 avg|Condition 2 avg|Condition 3 avg|Condition 4 avg|Condition 5 avg|Count|
|---------|---------------|---------------|---------------|---------------|---------------|-----|
10|305.273576714|251.587613042|356.836996948|341.874457557|251.232639662|132|
16|385.570965232|832.270083657|505.198627051|527.698488265|555.521494575|148|

### RPKM
Chromosome|Condition 1 avg|Condition 2 avg|Condition 3 avg|Condition 4 avg|Condition 5 avg|Count|
|---------|---------------|---------------|---------------|---------------|---------------|-----|
10|0.000502440166383|0.000418485130638|0.000578489098124|0.000526065135766|0.000369002463001|132|
16|0.000634599109456|0.00138437918494|0.000819006719134|0.000812005023296|0.00081593219744|148|


## expression.csv
This csv file contains the average normalized RPKM or TPM score for each isochore class. A subset of the results for macaca mulatta described in [Input Files](https://github.com/lorrainea/IsoXpressor/wiki/Input-Files) will look like the following:

### TPM

isochore family|Condition 1 avg|Condition 2 avg|Condition 3 avg|Condition 4 avg|Condition 5 avg|Count|
|--------------|---------------|---------------|---------------|---------------|---------------|-----|
H2|474.097261857|555.920331097|584.130279518|638.899613873|595.232392366|659|
L1|28.4674188917|43.1051428263|32.5602456561|39.8388638382|65.5011596254|528|


### RPKM
isochore family|Condition 1 avg|Condition 2 avg|Condition 3 avg|Condition 4 avg|Condition 5 avg|Count|
|--------------|---------------|---------------|---------------|---------------|---------------|-----|
H2|0.000780301753243|0.000924705272929|0.000946967386999|0.000983117646503|0.000874258293574|659|
L1|4.68536282713E-05|7.1700117143E-05|5.27852977841E-05|6.13027292637E-05|9.62060075623E-05|528|


## chromosome_profiles Folder
This folder will contain a visual representation of the chromosome profiles as seen below.
![Chromosome 19 RPKM](https://github.com/lorrainea/IsoXpressor/blob/master/ch19_RPKM.jpg)

