Setting up GCP required using an @utexas Gmail account to redeem the coupon code for this class. However, @utexas accounts are not allowed to use GCP, and we had to switch to a personal account to create and deploy our website. After setting up a GCP account, billing alerts were created just in case a charge came through. One nice feature we discovered from GCP was that using the same email for GCP and Github allowed us to automatically link the two, and we could pull in our application from the Github repository by running the following command in the GCP console: `git pull`

To deploy the application we just ran: `gcloud app deploy`

To setup Namecheap, we used our free one year trial that came with Github education. To link with the GCP domain, we simply set the DNS settings so that the two domains point to each other. 

