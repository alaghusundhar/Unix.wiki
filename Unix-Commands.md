Command to Copy a file from the Remote Server to Local Machine

scp username@remote:/file/to/send /where/to/put


Unix Commands

Command use to get the hostname

hostname or hostnamectl

File to change the hostname 

sudo vi /etc/hostname

Command to check the previously access directory

Cd -

Command to check the user home directory

Cd ~

Command to create the parent and child Subdirectores

Mkdir -p 1/2/3/4/5/6

Command to delete a empty directory

rmdir

Command to forcefully delete the directory and its subdirectories

rm -rf <directorynane>

Command to safely delete a file since the below command will delete only after our confirmation
rm -i file1.txt 

Command to check the history of the commands used 

history

Command to execute a command from the history

!40 (40 is the line number from the history command )

Command to check the flavor of machine installed	
uname -a

Command to check the system date 

date

Command to check the dates in different formats 

date +%D. (Instead of D , we can give anywhere from A to z for different options)  

eg date +%d-%m-%Y will return in format 03-04-2020 for April 3rd 

Command to create a file name with the date appended 

touch sample-`date +%d-%m-%Y`. (Please note its not a single quotes, its the quotes in the ~ key)

Command to create files with series of numbers

touch countfile-{1..10}.txt

Command to Open the file with the LineNumber

cat -n catfile.txt

Command to Open the file with the LineNumber without the empty lines

cat -b catfile.txt

Command to Copy the list of extension to a directory

cp *.txt directorytwo

Command to Copy the list of extension files to a directory with persisting the timestamp and file data

cp -pv *.txt directorytwo

Command to Copy the complete directory content to another directory 
cp -Rv directorythree directoryfour

Command to delete the history

History -c 

Command 

who, who -d, who -r , who -a, w

Ps -aux

Command to check the process running by a specific user

ps -U vagrant


-rw-rw-r-- 1 vagrant vagrant  0 Apr  4 12:45 countfile-5.txt

rwx - User
rwx - Group
rwx - Others

chmod u+rwx countfile-10.txt
chmod g+rwx countfile-10.txt
chmod o+rwx countfile-10.txt

Command to change the group of the file name
sudo chgrp root countfile-10.txt

Command to Zip / Tar the file name

tar -cvzf etc.tar.gz /etc*

Command to Extract 
tar -xvf etc.tar.gz

Command to find the files throughout the server

find / -iname etc.tar.gz

stdin - 0, stdout -1, stderr - 2

Command to Redirect the output to a file . THe same can be done for redirecting input and error as well with respective param ie 0/2
find /home/vagrant -iname catfile.txt 1> abcd.txt

Command to redirect both output and error to a file
find /home/vagrant -iname catfile.txt > abcd.txt 2>&1

Command to Search for a keyword and print next 2 lines in the file

grep First -A 2 grepexercise.txt

Command to search for a keyword and print 1 line above and below from the file

grep THIS  -C 1  grepexercise.txt

grep THIS  -B 1  grepexercise.txt

grep THIS  -A 1  grepexercise.txt

Command to search recursively 

grep -ril /home/vagrant

Command to change the Color of the grep results

export GREP_COLOR='1;30;43'

Command to grep for the number of occurrences of keyword in the file	

grep -ci is grepexercise.txt 

grep -l this grep*

Command to search for a keyword at the end of the line

grep "Line$" grepexercise.txt

Command to Archive a file 

tar -cvf myarchive.tar *.txt

Command to add a file to already archived file

zip myzipfile.zip *.txt

VI Editor

Dd -delete current cursor positioned line
D5d or 5dd - Delete 5 lines below of cursor position
X- delete single character
Yy - copy Lin current cursor position line
Y5y or 5yy - Copy 5 lines below to cursor
p - paste copied lines below the cursor
P - paste copied lines above the cursor
Dw -Delete single word
u - undo last action
U - undo all the changes to the current line
J - join the line
. Read last action
W - will move to the beginning of the next word
nw - will move to the nth word begining
b - will move beginning of the previous word
nb - will move beginning of nth previous words
{  - move backward one paragraph
} - move forward one paragraph
0 - will go to home position
$ - will go to end of line position
Shift + G = go to last line of the file
Shift + h = go to first line of the screen
Shift + Z = Save and Quit
n= Search strings from top to bottom
N = Search from bottom to top
i = insert data before the cursor position
I = Insert content starting of the line
a =it will append current line characters
A= It will append characters from end of the line
o= It will insert a new line below the cursor
O = it will insert a new line above the cursor
S = substitute the stream
r= replace the current characters

Home key to go to the home of the line
End key to go to the end of the line

Ex-Mode

Esc Key to change the mode to execute mode

:q - Quit file
:w - Write file
:wq - Save & Quit
:x - Save & Quit
:q! = Quit forcefully
:1 == go to first line of the file
:set nu == set the line numbers
:set non == remove the line numbers
:<specify line number> = goto specified line number 
:r /root/test = copy the content of the test file in cursor Current position
:r !date = the command output will paste in current cursor position

man
pinfo
whatis	

rpm -qa | grep -i openssh

Command to change the password for a user
passwd alagu

Command to copy the rsa public key to the remote server authorized keys
ssh-copy-id vagrant@127.0.0.1 -p 2222

Command to check for the Zombie Process
ps -aux | grep Z

Command to check the process running on a current user
ps -a

Command to check the process tree
pstree

Command to check the process running sorted with high memory utilization 

ps -aux --sort=-pmem

Command to check the process 
ps -e -o pid,uname,pmem

jobs

screen

Command to list the SIGNAL to process
kill -l

Command to list the process run by root

pgrep -u root

Priority of the process is between -20 to 20

sudo fdisk -l

Types of Partition

Primary , Extended , Logical

We can create only 4 primary partition 

Command used to substitute a keyword in the line
cat user.csv | sed -n 's/Alagu/Sundar/p'

Only for line 2 to3 replace test with prod keyword
cat user.csv | sed '2,3 s/test/prod/g'

File/location of the file set up for adding any new user
/etc/default/useradd

Directory location to specify a default files to be copied when a new user is created 
/etc/skel

vi /etc/login.defs

useradd -u 2500 -g billa -c "rhcsa administrator" -d /opt/ -p rhcsa@123 rhcsauser123

List blocks configured on the device
lsblk