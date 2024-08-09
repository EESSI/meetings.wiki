# Public dashboard for EESSI (MultiXscale Task 5.2)

## Meeting 2024-08-09

- attending:
    - SURF: Casper, Satish, Maksim
    - UGent: Kenneth, Lara

- matrix overview of test results
    - software as rows, systems/partitions as columns
    - could be made clickable to "zoom in"
        - click on a box: zoom in to that software on that system, show results for different software versions
        - click on a row/colum: zoom in to software/system
    - collapse multiple related columns into one, for example for Magic Castle/Deucalion
    - could introduce extra color for systems that are down/maintenance (blue/gray), maybe together with a message
    - would be good to have a timestamp on overview page
- script to ingest data now checks for duplicates to avoid having duplicate data into Elasticsearch
    - currently limited to 10k results in a single JSON
    - injecting data is now a matter of seconds (not minutes)
- Maksim/Caspar will soon look into set up cron jobs on Vega/Karolina to feed live data into dashboard
- Lara/Kenneth will be in Amsterdam 21-23 Oct
    - could meet @ SURF on Wed 23 Oct 14:00 CEST
    - could look into setting up dashboard on system managed by EESSI team?
        - in VM on AWS/Azure?
        - ideally deployed via Ansible playbook (with some help from Bob @ RUG)
    - current dev setup is done via Docker container
    - Maksim can prepare instructions a couple of weeks before meeting @ SURF
- to integrate dashboard into EESSI docs, can be done via dedicated webview component
- some simple password-based authentication to prevent publishing all data would be good to have
- next sprint @ SURF last week of October