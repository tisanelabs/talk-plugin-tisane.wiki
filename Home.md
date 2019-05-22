# Cheatsheet for the Project

## Running the Talk service

The Talk service is started by `yarn watch:server`. However, if you are running it while logged on via SSH, it will stop when you log out. 

To keep it running, use `tmux` as discussed in [these Stackoverflow pages](https://askubuntu.com/questions/8653/how-to-keep-processes-running-after-ending-ssh-session).
To restart, you have to kill tmux by [issuing the `pkill -f tmux` command](https://askubuntu.com/questions/868186/how-to-kill-all-tmux-sessions-or-at-least-multiple-sessions-from-the-cli). 