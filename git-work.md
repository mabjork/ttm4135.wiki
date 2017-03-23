$cd /home/gr31/apache/htdocs/personalbranches 

$mkdir pavelpo

$cd pavelpo

$git clone https://github.com/mabjork/ttm4135.git



change group.conf file. Copy last <virtualhost> and listen port

change port to next one

change to yours 2 paths to your directory (pavelpo to mabjork, for example)

restart apache

make changes in your branch (cd /home/gr31/apache/htdocs/personalbranches/pavelpo)

$git add .

$git commit -m "done task #666"

$git pull https://github.com/mabjork/ttm4135.git

$git push

$cd /home/gr31/apache/htdocs/site

$git pull