# Queue Setup

If making use of mailing lists, it's **highly recommended** to set up queue handling. This helps by making it so that sending out mailing list entries is displaced to the site's task queue, which can then be handled gradually in the background rather than all at once when you submit an entry to be sent to a mailing list's subscribers.

First, ensure that `QUEUE_CONNECTION` in your .env file is set to `database`. (If desired, you may use another queue driver; however, that is outside the scope of this guide.)

Per the [Laravel documentation](https://laravel.com/docs/9.x/queues#supervisor-configuration) (from which these instructions are derived), it's recommended to use a process monitor for Linux called Supervisor.

Supervisor can be installed on Ubuntu via the following command:

```
sudo apt-get install supervisor
```

Once installed, run `sudo nano /etc/supervisor/conf.d/laravel-worker.conf` to create a configuration file for queue handling. An example configuration file is as follows; replace `your_username` and `site-name.com` as appropriate.

```
[program:laravel-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /home/your_username/site-name.com/www/artisan queue:work --sleep=3 --tries=3 --max-time=3600
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
user=your_username
numprocs=8
redirect_stderr=true
stdout_logfile=/home/your_username/site-name.com/www/worker.log
stopwaitsecs=3600
```

Once finished, press CTRL+X, and then CTRL+Y to save the configuration file.
You will then need to update Supervisor with the new configuration file. Run the following, letting each complete before the next one:

```
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl start laravel-worker:*
```

At this point Supervisor should be successfully handling your site's queue!