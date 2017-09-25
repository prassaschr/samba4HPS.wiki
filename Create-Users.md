Για να δημιουργήσετε-εισάγετε χρήστες στο σύστημα έχετε στη διάθεση σας δυο διαφορετικούς τρόπους:
1. Χρησιμοποιώντας το script εισαγωγής πολλαπλών χρηστών (addusers.sh) και του αρχείου CSV (addusers.csv). Τροποποιείστε ανάλογα το αρχείο CSV και εκτελέστε το αρχείο bash ώστε να εισάγετε στο σύστημα σας τους χρήστες.
2. Δημιουργήστε χρήστες χειροκίνητα με τις παρακάτω εντολές
useradd -M -s /sbin/nologin username
passwd username
smbpasswd -a username
smbpasswd -e username
usermod -G groupPublic username


In order to create users there are two different options:
1. Making use of the import script (addusers.sh) and CSV (addusers.csv) file. You can change the CSV file as you like and run the script to import multiple users at once.
2. Create a user (manualy) with the commands shown bellow

useradd -M -s /sbin/nologin username
passwd username
smbpasswd -a username
smbpasswd -e username
usermod -G groupPublic username