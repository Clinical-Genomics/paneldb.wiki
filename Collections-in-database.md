Collections in database:

### bait_set-collection 

Information about bait-set
1. _id: baitSet_id
2. version: 								
3. genomic_build:							
4. added_by:							
5. genes: [gene_id1, gene_id2 … ]			
6. intervals: [interval_id1, interval_id2 … ]		
7. baits: [bait_id1, bait_id2 … ]    }				
			
1. created automatically in mongo
2. automatically when adding a version of an already existing bait-set
3. from bed-file or web-app
4. from web-app (logged in user)
5. imported from Scout?
6. from bed-file
7. from bait-set collection

###baits:

{	_id: 	build_chr_start_stop								created in mongo
	genomic_build:						from web-app when importing the baits
	chr:									from bed-file
	chr_start:								from bed-file
	chr_stop:								from bed-file
	bait_set: [ baitSet_id1, baitSet_id2 …]		from bed-file import, created in 		bait_set while importing bed-file
	genes: [ gene_id1, gene_id2 … ]    ]			from Scout, decided from chr_start and stop?	

###user:
registered user of tool

{	_id: 
	rights:  (for example admin/user/guest) }

###genes: (imported from Scout?)

{	id: gene_id
	exons: [ chr:  
		start: 
		stop: ]
	chr:
	start:
	stop:    
	transcripts:  ]



###???  intervals:   ???

{	_id:
	start:
	stop:
	genes: [ gene_id1, gene_id2 … ]
	covered_baits: [ bait_id1, bait_id2 … ]   }



###hotspots:



###performance: