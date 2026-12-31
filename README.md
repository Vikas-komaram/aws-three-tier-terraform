# Three-Tier AWS Architecture (Terraform)
Load balancer -> Auto Scaling web servers -> private MySQL RDS, with a CPU alarm.

    terraform init
    terraform plan
    terraform apply
    terraform destroy   # run when finished: these resources can cost money

Starter version: app servers use public subnets to avoid NAT costs, and the web page is default nginx (not yet connected to the database).
