# Admin: Cleanup Failed Refunds

## What

Task for cleaning up old Payment and order history data left in the database, after an attempted refund payment has been stored for an order, but after a different, successful refund payment has been made.

## To cleanup the data

1. SSH into the remote LO developer instance
2. Run the Rake task "admin:cleanup_refunds".

### 1. SSH into the remote LO developer instance

(We call this machine "lodev" for short.)

* IP Address: `107.170.160.9`
* Username: `vagrant`
* Password: (see Anna)

To login via SSH, you can either...

* `ssh vagrant@107.170.160.9` from the command-line, if you're familiar with cmd-line ssh tools, or...
* Use the Windows app [Putty](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) 

Once logged in, you should see a prompt like

    vagrant@localorbit:~  2.1.2
    ] _

### 2. Run the Rake task "admin:cleanup_refunds".

    cd localorbit
    rake admin:cleanup_refunds

This takes a moment to warm up.  Eventually you'll see output like this:

    Running `rails runner tools/admin/cleanup_refunds.rb` attached to terminal... up, run.5795
    ** [NewRelic][12/10/14 15:32:01 +0000 eeb1ab99-07a7-4a8e-85fa-71bcfeacceb2 (2)] INFO : Starting the New Relic agent in "production" environment.
    ** [NewRelic][12/10/14 15:32:01 +0000 eeb1ab99-07a7-4a8e-85fa-71bcfeacceb2 (2)] INFO : To prevent agent startup add a NEWRELIC_AGENT_ENABLED=false environment variable or modify the "production" section of your newrelic.yml.
    ** [NewRelic][12/10/14 15:32:01 +0000 eeb1ab99-07a7-4a8e-85fa-71bcfeacceb2 (2)] INFO : Reading configuration from config/newrelic.yml
    ** [NewRelic][12/10/14 15:32:01 +0000 eeb1ab99-07a7-4a8e-85fa-71bcfeacceb2 (2)] INFO : Environment: production
    ** [NewRelic][12/10/14 15:32:01 +0000 eeb1ab99-07a7-4a8e-85fa-71bcfeacceb2 (2)] INFO : No known dispatcher detected.
    ** [NewRelic][12/10/14 15:32:01 +0000 eeb1ab99-07a7-4a8e-85fa-71bcfeacceb2 (2)] INFO : Application: Local Orbit
    ** [NewRelic][12/10/14 15:32:01 +0000 eeb1ab99-07a7-4a8e-85fa-71bcfeacceb2 (2)] INFO : delayed_job not available: No DJ worker present
    ** [NewRelic][12/10/14 15:32:01 +0000 eeb1ab99-07a7-4a8e-85fa-71bcfeacceb2 (2)] INFO : Installing Net instrumentation
    ** [NewRelic][12/10/14 15:32:01 +0000 eeb1ab99-07a7-4a8e-85fa-71bcfeacceb2 (2)] INFO : Installing DelayedJob instrumentation [part 1/2]
    ** [NewRelic][12/10/14 15:32:01 +0000 eeb1ab99-07a7-4a8e-85fa-71bcfeacceb2 (2)] INFO : Installing ActiveRecord 4 instrumentation
    ** [NewRelic][12/10/14 15:32:01 +0000 eeb1ab99-07a7-4a8e-85fa-71bcfeacceb2 (2)] INFO : Installing middleware-based Excon instrumentation
    ** [NewRelic][12/10/14 15:32:01 +0000 eeb1ab99-07a7-4a8e-85fa-71bcfeacceb2 (2)] INFO : Installing deferred Rack instrumentation
    ** [NewRelic][12/10/14 15:32:01 +0000 eeb1ab99-07a7-4a8e-85fa-71bcfeacceb2 (2)] INFO : Installing Rails 4 view instrumentation
    ** [NewRelic][12/10/14 15:32:01 +0000 eeb1ab99-07a7-4a8e-85fa-71bcfeacceb2 (2)] INFO : Installing Rails 4 Controller instrumentation
    ** [NewRelic][12/10/14 15:32:01 +0000 eeb1ab99-07a7-4a8e-85fa-71bcfeacceb2 (2)] INFO : Installing Rails4 Error instrumentation
    ** [NewRelic][12/10/14 15:32:01 +0000 eeb1ab99-07a7-4a8e-85fa-71bcfeacceb2 (2)] INFO : Finished instrumentation
    ** [NewRelic][12/10/14 15:32:01 +0000 eeb1ab99-07a7-4a8e-85fa-71bcfeacceb2 (2)] INFO : Reporting to: https://rpm.newrelic.com/accounts/772122/applications/3839699




    ***************************************************************

    Connected to LocalOrbit environment 'dev3'

    ***************************************************************
    Clean up Payments and Order History
    (Type quit to leave.)
    Enter the order number or id> _

You may then enter either an order's Order Number or ID.  Eg,

    Enter the order number or id> LO-14-SPRINGFIELD-0000113
...or...
    Enter the order number or id> 5344

You will be show a blob of Payment details, then asked if it's OK to delete the pament:

    >>> OK TO DELETE PAYMENT ??? <<<
    (...payment details here...)
    Type 'delete'> _

Enter "delete" to remove the Payment and related order history.

Enter "quit" to exit the tool:

    Enter the order number or id> quit

