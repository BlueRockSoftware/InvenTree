We have locked this release at 0.14.3.  To upgrade to a newer version update the
yaml files to pull the new image, it will take updating the deploy.yaml and the
worker-deploy.yaml.  Lastly you will need to update the database migration job
and run that job.

Periodically we will need to run the certbot job as well to update the SSL cert.