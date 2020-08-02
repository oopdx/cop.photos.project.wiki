First upload the CSV file to the server

> docker container cp <./path/to/your_file.csv> openoversight_web_1:/usr/src/app/OpenOversight
once you copy the csv to the container
you can run the bulk uploader from within the  container. to chroot into the container:

> docker exec -it openoversight_werb_1 /bin/bash

once your in the container, you should be able to see ./<your_file.csv> with ls

Then run running 

> flask bulk_add_officers <your_file.csv>

