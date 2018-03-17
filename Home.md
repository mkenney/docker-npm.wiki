# Examples

I've been using this tool for a couple years now and I have run into several difficulties with the nature of Docker and some of the use-cases I've had over that time, and I thought I should document some of those problems and the solutions I've come up with in case they could be helpful to anyone else.

By the way, this wiki is public so if you have your own solution you like, _please_ feel free to add it and put a link in the sidebar file.

Most of the issues my coworkers and I have run into are related to the [`/run-as-user`](https://github.com/mkenney/docker-scripts/blob/master/container/run-as-user) script used as the container entrypoint. Essentially, this script enables a process that executes to run as a specified UID and GID in the system.
