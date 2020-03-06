#!/bin/bash  
SERVERDIR=`dirname "$0"` 
export LD_LIBRARY_PATH=.  

count=1  
printf "%s\n\n" "starting infinite serverloop"  

while true  
do  
	printf "%s\n\n" "(current-loop = $count)"  
	./7DaysToDieServer.x86_64 -logfile $SERVERDIR/ServerLogs/output_log__`date +%Y-%m-%d__%H-%M-%S`.txt -quit -batchmode -nographics -dedicated -configfile=$SERVERDIR/SaveGames/pve_vp_200125.xml

	printf "%s\n\n" "waiting for server to settle down"  
	sleep 10  
	count=$((count + 1))

done  
