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

To login via ssh, you an either

* `ssh vagrant@107.170.160.9` from the command-line, if you're familiar with cmd-line ssh tools, or...
* Use the Windows app [Putty](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) 
