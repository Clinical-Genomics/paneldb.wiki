Collections in database:

### 1. bait_set-collection 

```
_id: baitSet_id
version: 								
genomic_build:							
added_by:							
genes: [gene_id1, gene_id2 … ]			
intervals: [interval_id1, interval_id2 … ]		
baits: [bait_id1, bait_id2 … ]
``` 				

### 2. baits-collection

```
_id: build_chr_start_stop								
genomic_build:	
chr: 
chr_start: 
chr_stop: 
bait_set: [ baitSet_id1, baitSet_id2 ]		
genes: [ gene_id1, gene_id2 ]
```			

### user-collection:

registered user of tool

```
_id: 
rights:  (for example admin/user/guest) 
```

### genes-collection (imported from Scout?)

```
id: gene_id
exons: [ chr:  
	start: 
	stop: ]
chr:
start:
stop:    
transcripts:  
```



### intervals-collection   ???

```
_id:
start:
stop:
genes: [ gene_id1, gene_id2 … ]
covered_baits: [ bait_id1, bait_id2 … ]   }
```


### hotspots-collection



### performance-collection