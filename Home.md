crt.sh : curl -s https://crt.sh/\?q\=\%.paytm.com\&output\=json | jq -r '.[].name_value' | sed 's/\*\.//g' | sort -u

httprobe: cat paytm.com.txt | httprobe -c 50 -t 3000 | tee -a ~/tools/lazyrecon/paytm.com/recon-2019-09-26/live-responsible.txt

WC: To get count from live websites: cat live-responsible.txt | wc -l

Dirsearch :

cat ~/tools/lazyrecon/paytm.com/recon-2019-09-26/live-responsible.txt | xargs -P 50 -I % sh -c python3 dirsearch.py -e php,asp,aspx,jsp,html,zip,jar -t 50 | tee -a ~/tools/lazyrecon/paytm.com/recon-2019-09-26/dirsearchresults.txt

Sublist3r:  python3 ~/tools/Sublist3r/sublist3r.py -d $domain -t 10 -v -o ./$domain/$foldername/$domain.txt

Amass: 
amass enum -src -brute -min-for-recursive 2 -d ~/tools/lazyrecon/paytm.com/recon-2019-09-26/live-responsible.txt -w ~/tools/SecLists/Discovery/DNS/dns-Jhaddix.txt

Aquatone:
cat ~/tools/allresults/reults.txt | aquatone -chrome-path /snap/bin/chromium -out ~/tools/allresults/aqua_out -threads 5