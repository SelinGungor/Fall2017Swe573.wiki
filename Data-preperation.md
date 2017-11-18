happiness  
anger  
sad  
worry  
fun  
boredom  


Clean data which contains specific char-->   
sed -i ‘/^@/d’ anger.csv  

Delete line if contains that word -->  
sed -i '' '/happy/d' ./infile


change char -->  
sed -i '' 's/~/,/g' ./worry.txt