# symbIoTe
Το υποσύστημα symbIoTe βασίζεται σε αρχιτεκτονική μικρουπηρεσιών- (micro-service) και τα στοιχεία λογισμικού που το απαρτίζουν είναι ενσωματωμένα σε Docker  περιβάλλον. Η εγκατάσταση του υποσυστήματος βασίζεται σε περιβάλλον Kubernetes  ή Docker Swarm . Τα Docker images κάθε μικρο-υπηρεσίας είναι διαθέσιμα στο DockerHub  καθώς και οι οδηγίες για την εκτέλεση και διαμόρφωση τους, οι οποίες περιγράφονται παρακάτω για Ubuntu Linux λειτουργικό σύστημα.
## symbIoTe Core deployment
### Δημιουργία φακέλου διαμόρφωσης
* Ο χρήστης δημιουργεί το φάκελο π.χ. symbiote-core στο μηχάνημα που θα χρη-σιμοποιηθεί: mkdir symbiote-core.
* Μεσα στον φάκελο symbiote-core πρέπει να δημιουργηθεί ένας φάκελος configuration 
cd symbiote-core
mkdir configuration
### Δημιουργία πιστοποιητικού Core AAM certificate 
Αρχικά πρέπει να δημιουργηθεί ένας φάκελος αποθήκευσης κλειδιών τύπου PKCS12 που να περιέχει ένα πιστοποιητικό με τα παρακάτω χαρακτηριστικά:
* αυτουπογεγραμμένο (self signed).
* με ενεργοποιημένη την ιδιότητα CA (Certificate Authority).
* με τις ακόλουθες παραμέτρους κρυπτογράφησης:
   - SIGNATURE_ALGORITHM=SHA256 με το ECDSA
   - CURVE_NAME=secp256r
   - KEY_PAIR_GEN_ALGORITHM=ECDSA
* με την τιμή CN (Common Name) που έχει οριστεί σύμφωνα με το πεδίο CORE_AAM_INSTANCE_ID (τρέχουσα τιμή SymbIoTe_Core_AAM) και ορίζεται στο αρχείο AAMConstants.java.
* με το όνομα καταχώρησης πιστοποιητικού "SymbIoTe_Core_AAM ".
Αυτός ο φάκελος (folder) κλειδιών θα χρησιμοποιηθεί για την αυτόματη εκκίνηση της μικρο-υπηρεσίας AAM ως Core AAM μικρο-υπηρεσίας. Για την επαλήθευση των χρηστών και εφαρμογών (third-party users), η υπηρεσία Core AAM αξιοποιεί το Java KeyStore, του οποίου η διαδικασία δημιουργίας περιγράφεται παρακάτω.

Έκδοση πιστοποιητικού SSL
Η έκδοση του πιστοποιητικού SSL επιτυγχάνεται από κάποια αρχή έκδοσης SSL πι-στοποιητικού (CA) όπως το Let’s Encrypt  και για την έκδοσή του μπορεί να χρησι-μοποιηθεί το εργαλείο certbot .
* Εγκαταστήστε το certbot:
*    		sudo apt-get install software-properties-common
*    		sudo add-apt-repository ppa:certbot/certbot
*    		sudo apt-get
*    		sudo apt-get install certbot python-certbot-apache
* Αποκτήστε το πιστοποιητικό εκτελώντας την εντολή
certbot --apache certonly
* Η θύρα Apache (80 από προεπιλογή) θα πρέπει να είναι προσβάσιμη από έξω στο τείχος προστασίας σας. Επιλέξτε αυτόνομο (επιλογή 2) και εισα-γάγετε το όνομα τομέα σας.
* Μετά την επιτυχή εκτέλεση, πλοηγηθείτε στην τοποθεσία:
/etc/letsencrypt/live/<domain_name>/ 
όπου μπορείτε να βρείτε το πιστοποιητικό και το ιδιωτικό κλειδί σας (5 αρχεία συνολικά, cert.pem, chain.pem, fullchain.pem, privkey.pem, RE-ADME).
Δημιουργία Java Keystore με το εκδοθέν πιστοποιητικό SSL, που απαιτείται για την ανάπτυξη Core AAM
Για τη δημιουργία Java Keystore που περιέχει το πιστοποιητικό, χρησιμοποιήστε τοην εφαρμογή KeyStore Explorer .
* (προαιρετικά) Επιθεωρήστε τα ληφθέντα αρχεία επιλέγοντας από το μενού “Επιθεώρηση” --> “Επιθεώρηση αρχείου”.
* Επιλέξτε “Δημιουργήστε ένα νέο Keystore” --> “PKCS #12”.
* Επιλέξτε “Εργαλεία” --> “Εισαγωγή ζεύγους κλειδιών” --> “PKCS #12”.
* Αποεπιλέξτε το “Κρυπτογραφημένο ιδιωτικό κλειδί”.
Περιηγηθείτε και ορίστε το ιδιωτικό σας κλειδί (*privkey.pem*)
Περιηγηθείτε και ορίστε το πιστοποιητικό σας (*fullchain.pem*)
* Επιλέξτε “Εισαγωγή” --> πληκτρολογήστε ψευδώνυμο για το πιστοποιητι-κό για αυτόν τον χώρο αποθήκευσης κλειδιών.
* Εισαγάγετε τον κωδικό πρόσβασης.
* Επιλέξτε “Αρχείο” --> “Αποθήκευση” --> εισάγετε τον κωδικό πρόσβασης που έχετε ορίσει προηγουμένως --> <όνομα αρχείου>.p12 π.χ. core.p12.
Το όνομα αρχείου θα χρησιμοποιηθεί ως παράμετρος διαμόρφωσης του στοιχείου Platform AAM:  server.ssl.key-store=classpath:core.p12
* Αντιγράψτε το core.p12 keystore αρχείο στο φάκελο configuration.
### Δημιουργία φακέλων για την ανάπτυξη (deployment) του symbIoTe core 
Από το αποθετήριο πρέπει να αντιγραφούν τα παρακάτω αρχεία στον φάκελο configuration:
-	AuthenticationAuthorizationManager folder,
-	CoreConfigProperties folder,
-	CoreInterface folder,
-	bootstrap.properties file,
-	nginx-ngrok.conf,
-	nginx-prod.conf,
-	nginx.conf.
Οι παράμετροι που έχουν χαρακτηριστεί ως FILL ME πρέπει να συμπληρωθούν στα παρακάτω αρχεία:
-	CoreConfigProperties/application.properties
-	AuthenticationAuthorizationManager/bootstrap.properties
-	bootstrap.properties
Στον φάκελο CoreConfigProperties πρέπει να γίνουν οι απαραίτητες αλλαγές για τα αρχεία *.properties (π.χ. Mongodb, rabbitMQ credentials):
o	Κλωνοποιούμε το φάκελο:
git clone https://github.com/symbiote-h2020/SymbioteCore.git configura-tion/CloudConfigProperties¨
o	κανουμε ότι άλλαγές απαιτούνται μέσα στο φάκελο CoreConfigProperties (cd CoreConfigProperties)
o	υποβάλλουμε τις αλλαγές (commit):
git commit -am "SymbIoTe Core configuration"
cd ..
### Δημιουργία docker volumes για την ανάπτυξη (deployment) σε Docker περιβάλλον 
Τα παρακάτω βήματα γίνονται μέσα στο φάκελο configuration.
Δημιουργούμε τα docker volumes για τη διατήρηση των CoreConfigProperties με την παρακάτω εντολή:
`docker container run --rm -v $PWD/CoreConfigProperties:/source -v {docker stack name}_symbiote-vol-config:/home/CoreConfigProperties -w /source alpine cp -r . /home/CoreConfigProperties/`
επιλέγοντας το όνομα {docker stack name}  που θέλουμε να δώσουμε στο docker stack όπως “symbiote-core”.
Στη συνέχεια πρέπει να αντιγραφούν στο φάκελο configuration τα docker-compose files που απαιτούνται και είναι διαθέσιμα στο αποθετήριο:
-	docker-compose-swarm-core.yml 
-	docker-compose-prod-swarm-core.yml 
Σε περίπτωση ύπαρξης διαμεσολαβητή (proxy) πρέπει να προστεθούν οι απαραίτητες ρυθμίσεις για τον διαμεσολαβητή (JAVA_HTTP_PROXY, JAVA_HTTPS_PROXY, JAVA_SOCKS_PROXY, JAVA_NON_PROXY_HOSTS) στο docker-compose-swarm-core.yml και docker-compose-prod-swarm-core.yml αρχεία.
### Διαμόρφωση μικρο-υπηρεσίας NGINX για την ανάπτυξη (deployment) σε Docker περιβάλλον 
Δημιουργούμε μέσα στον φάκελο configuration τον φάκελο nginx-certificates και αντιγράφουμε στον φάκελο nginx-certificates τα αρχεία πιστοποιητικών
* fullchain.pem and privkey.pem που δημιουργήσαμε προηγουμένως στον φάκελο /etc/letsencrypt/live/<domain_name>/  (ή εναλλακτικά με symbolic links):
* `sudo cp /etc/letsencrypt/live/{your domain}/fullchain.pem nginx-certificates/`
* `sudo cp /etc/letsencrypt/live/{your domain}/privkey.pem nginx-certificates/`
* `sudo chown -R {user}:{group} nginx-certificates`
### Ανάπτυξη σε περιβάλλον Docker Swarm
*	Εκτελούμε την εντολή docker swarm init αν ο κόμβος δεν είναι swarm manager. Χρησιμοποιούμε swarm mode ώστε τα Docker secrets να είναι κρυπτογραφημένα και διαθέσιμα μόνο στα swarm services και όχι σε standalone containers. 
*	Η ανάπτυξη γίνεται με την εντολή docker stack deploy -c docker-compose-swarm-core.yml -c docker-compose-prod-swarm-core.yml {docker stack name}
όπου {docker stack name} είναι το όνομα που επιλέξαμε για το docker stack και χρησιμοποιήσαμε και παραπάνω για τη δημιουργία των volumes. 
*	Με την εντολή docker stack ls μπορούμε να δούμε το stack και τον αριθμό των υπηρεσιών που δημιουργήθηκαν.
*	Με την εντολή docker service ls ελέγχουμε τη λίστα των μικρο-υπηρεσιών που τρέχουν στο {docker stack name} stack. Περιμένουμε λίγο μέχρι ο αριθμός των tasks (replicas) για κάθε υπηρεσία παραπάνω να μην είναι 0. 
*	Με την εντολή docker logs <container id> -f μπορούμε να δούμε την κατάσταση μίας μικρουπηρεσίας και αν έχει σηκωθεί επιτυχώς Σε αυτήν την περίπτωση θα εμ-φανίζεται το μήνυμα στα logs 'Started in … seconds (JVM running for …)'.
*	Με την εντολή docker stack rm {docker stack name} κατεβάζουμε το stack και τις εφαρμογές που τρέχουν σε αυτό (Services, networks, secrets κλπ).
*	Με την εντολή docker swarm leave --force μπορούμε να σταματήσουμε το swarm mode του κόμβου.
## symbIoTe Cloud deployment
### Εγγραφή του ιδιοκτήτη της πλατφόρμας 
Ο ιδιοκτήτης της πλατφόρμας πρέπει να είναι εγγεγραμμένος χρήστης στην IoTFeds πλατφόρμα με τον ρόλο του “service owner”. Αναλυτικά τα βήματα παρουσιάζονται στο Κεφάλαιο 4 - AdminGUI-2. 
### Εγγραφή της ΙοΤ πλατφόρμας
Ο ιδιοκτήτης της πλατφόρμας μπορεί να συνδεθεί στο σύστημα μετά την επιτυχημένη εγγραφή του. Στη συνέχεια ο χρήστης πρέπει να εγγράψει την ΙοΤ πλατφόρμα του στο σύστημα. Αναλυτικά τα βήματα παρουσιάζονται στο Κεφάλαιο 4 - AdminGUI-4. 
### Διαμόρφωση των απαιτούμενων αρχείων παραμέτρων
Στη συνέχεια ο χρήστης μπορεί να κατεβάσει τα απαιτούμενα αρχεία για τη διαμόρφωση του υποσυστήματος (symbIoTe Cloud) για την επίτευξη επιπέδου διαλειτουργικότητας L1 (Πύλη ΙοΤ και μηχανή αναζήτησης) ή L2 (Ομοσπονδίες ΙοΤ), που περιγράφηκαν στο Π1.3, πατώντας στο πάνελ της πλατφόρμας το κουμπί “Get Configuration”.
 
Ο χρήστης συμπληρώνει τη φόρμα με τα επιθυμητά στοιχεία και κατεβάζει το αρχείο configuration.zip που περιέχει τα αρχεία παραμέτρων που απαιτούνται για την εγκατάσταση (deployment) των στοιχείων λογισμικού του symbIoTe Cloud σε Docker Swarm. 
 
### Δημιουργία φακέλου για την εγκατάσταση του symbIoTe Cloud με Docker Swarm
*	Ο χρήστης πρέπει να δημιουργήσει τον φάκελο για την εγκατάσταση, π.χ. iotfedsL2-cloud:
mkdir iotfedsL2-cloud
*	Μεταβαίνει στον φάκελο που δημιουργήθηκε:
cd iotfedsL2-cloud
*	Γίνεται αποσυμπίεση στο φάκελο iotfedsL2-cloud του αρχείου configuration.zip.
*	Μέσα στον φάκελο CloudConfigProperties:
Το αρχείο CloudConfigProperties/application.properties περιέχει τα URLs των διαλειτουργικών διεπαφων (interworking interfaces):
1.	coreInterface για την northbound κίνηση προς το symbIoTe Core, π.χ.
symbIoTe.core.interface.url = https://iotfeds-symbiotecore.intracom-telecom.com/coreInterface 
2.	cloudCoreInterface για southbound κίνηση από τις ΙοΤ πλατφόρμες (που τρέχουν το symbIoTe Cloud) προς το symbIoTe Core:
symbIoTe.core.cloud.interface.url = [ https://iotfeds-symbiotecore.intracom-telecom.com/cloudCoreInterface](https://intracom-core.symbiote-h2020.eu/cloudCoreInterface)
*	Στον φάκελο iotfedsL2-cloud:
*	Στο αρχείο AuthenticationAuthorizationManager/cert.properties υπάρχουν οι παρά-μετροι για τη διεύθυνση του symbIoTe core AAM (που είναι διαθέσιμος μέσα από το coreInterface):
coreAAMAddress = [https://iotfeds-symbiotecore.intracom-telecom.com/coreInterface](https://intracom-core.symbiote-h2020.eu/coreInterface) 
*	 Υποβολή (commit) των αλλαγών:
Μέσα στον φάκελο CloudConfigProperties εκτελούμε τις παρακάτω εντολές:
* `rm -r .git`
* `git init`
* `git config user.email [you@example.com](mailto:you@example.com)`
* `git config user.name "Your User Name"`
* `git add .`
* `git commit -m "Your platform’s name"`

*	Δημιουργία Docker volume για την διατήρηση της παραμετροποίησης του φακέλου CloudConfigProperties:
Μέσα στον φάκελο iotfedsL2-cloud εκτελούμε την επόμενη εντολή Docker αντικαθιστώντας το {docker stack name} με το επιθυμητό όνομα για τη δη-μιουργία του Docker stack (π.χ.,  iotfedsL2_cloud).
docker container run --rm -v $PWD/CloudConfigProperties:/source -v {docker stack name} _symbiote-vol-config:/home/CloudConfigProperties -w /source alpine cp -r . /home/CloudConfigProperties/
*	Διαμόρφωση των αρχείων Docker compose
o	Αντιγράφουμε στο φάκελο iotfedsL2-cloud τα παρακάτω Docker compose αρχεία που είναι διαθέσιμα στο αποθετήριο κώδικα:
`docker-compose-swarm-L2.yml `
`docker-compose-prod-swarm-L2.yml `
o	Σε περίπτωση ύπαρξης διακομιστή μεσολάβησης (proxy) στο docker-compose-swarm-L2.yml πρέπει να καθοριστούν οι σχετικές παράμετροι (proxy settings) αναλόγως: JAVA_HTTP_PROXY, JAVA_HTTPS_PROXY, JAVA_NON_PROXY_HOSTS
*	Διαμόρφωση της μικρο-υπηρεσίας NGINX που τρέχει στο symbIoTe Cloud L2 ser-vices docker stack
o	Η διαμόρφωση αφορά τα αρχεία nginx.conf και nginx-prod.conf που βρίσκο-νται στον φακελο iotfedsL2-cloud, ενώ τα αρχεία nginx.conf, nginx-prod.conf and nginx-ngrok μπορούν να αφαιρεθούν.
o	Η παράμετρος server_name στα nginx.conf και nginx-prod.conf αρχεία πρέ-πει να ανταποκρίνεται στο όνομα της πλατφόρμας που δόθηκε κατά την εγ-γραφή της π.χ test-platform. 
o	Απαιτείται στη συνέχεια η δημιουργία fullchain.pem και privkey.pem πιστο-ποιητικών , όπως για παράδειγμαμε χρήση certbot:
certbot --manual certonly --preferred-challenges dns -d <domain name> --email <admin email>
όπου θα ζητηθεί να καταχωρηθεί η εγγραφή DNS TXT κάτω από ένα συγκε-κριμένο domain name. Μετα τη δημιουργία των πιστοποιητικών το letsencrypt ενημερώνει τον χρήστη για ητνη τοποθεσία των αρχείων. Από την τοποθεσία αυτή τα πιστοποιητικά πρέπει να αντιγραφούν στην τοποθεσία που δηλώνεται στα αρχεία παραμέτρων του nginx, στον φάκελο δηλαδή nginx-certificates folder που πρέπει να δημιουργηθεί όπως παρακάτω:
Στο φάκελο  iotfedsL2-cloud ο χρήστης πρέπει να δημιουργήσει τον φάκελο nginx-certificates, όπου το nginx έχει διαμορφωθεί για να βρίσκει τα αρχεία fullchain.pem και privkey.pem files και όπου πρέπει να αντιγραφούν τα πι-στοποιητικά που δημιουργήθηκαν νωρίτερα:
* `mkdir nginx-certificates`
* `sudo cp /etc/letsencrypt/live/{your domain}/fullchain.pem nginx-certificates/`
* `sudo cp /etc/letsencrypt/live/{your domain}/privkey.pem nginx-certificates/`
* `sudo chown -R {user}:{group} nginx-certificates`
*	Εκτέλεση του symbIoTe L1/L2 Cloud services Docker Stack
o	Η αναπτυξηά (deployment) γίνεται μέσα από τον φάκελο iotfedsL2-cloud που έχουμε δημιουργήσει και πρέπει να έχει την παρακάτω δομή:
 
Εικόνα 5: Δομή φακέλου διαμόρφωσης και ανάπτυκης του symbIoTe Cloud σε Docker Swarm.
*	Εκτελούμε την εντολή docker swarm init αν ο κόμβος δεν είναι swarm manager. Χρησιμοποιούμε swarm mode ώστε τα Docker secrets να είναι κρυπτογραφημένα και διαθέσιμα μόνο στα swarm services και όχι σε standalone containers. 
*	Η ανάπτυξη γίνεται με την εντολή docker stack deploy -c docker-compose-swarm-L2.yml   -c docker-compose-prod-swarm-L2.yml {docker stack name}
όπου {docker stack name} είναι το όνομα που θα δώσουμε στο docker stack και χρησιμοποιήσαμε και παραπάνω για τη δημιουργία των volumes. 
*	Με την εντολή docker stack ls μπορούμε να δούμε το stack και τον αριθμό των υπηρεσιών που δημιουργήθηκαν.
*	Με την εντολή docker ps ελέγχουμε τη λίστα των μικρο-υπηρεσιών που τρέχουν στο {docker stack name} stack.
*	Με την εντολή docker image ls ελέγχουμε ότι όλες οι εικόνες images έχουν δη-μιουργηθεί (π.χ. οι εικόνες γίνονται pull από το Docker Hub την πρώτη φορά). Περιμένουμε λίγο μέχρι ο αριθμός των tasks (replicas) για κάθε υπηρεσία παραπά-νω να μην είναι 0. 
*	Με την εντολή docker logs <container id> -f μπορούμε να δούμε την κατάσταση μίας μικρουπηρεσίας και αν έχει σηκωθεί επιτυχώς. Σε αυτήν την περίπτωση θα εμφανίζεται το μήνυμα στα logs 'Started in … seconds (JVM running for …)'.
*	 Με την εντολή docker stack rm {docker stack name} κατεβάζουμε το stackκαι  τις εφαρμογές που τρέχουν σε αυτό (Services, networks, secrets κλπ).
*	 Με την εντολή docker swarm leave --force μπορούμε να σταματήσουμε το swarm mode του κόμβου.
