Collections in database

###bait_set 
Information about bait-set
{ 	_id:	baitSet_id							created automatically in mongo
	version: 								from ?
	genomic_build:							from bed-file or web-app
	added_by:							from web-app
	genes: [gene_id1, gene_id2 … ]			imported from Scout?
	intervals: [interval_id1, interval_id2 … ]		from bed-file
	baits: [bait_id1, bait_id2 … ]    }				from bed-file
			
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
