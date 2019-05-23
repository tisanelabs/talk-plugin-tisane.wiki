# Cheatsheet for the Project

## Talk

### Running the Service

The Talk service is started by `yarn watch:server`. However, if you are running it while logged on via SSH, it will stop when you log out. 

To keep it running, use `tmux` as discussed in [these Stackoverflow pages](https://askubuntu.com/questions/8653/how-to-keep-processes-running-after-ending-ssh-session).
To restart, you have to kill tmux by [issuing the `pkill -f tmux` command](https://askubuntu.com/questions/868186/how-to-kill-all-tmux-sessions-or-at-least-multiple-sessions-from-the-cli). 

### Configuration

Use `nano` or any other editor to edit the `.env` configuration file from the root Talk folder as described in the [Coral configuration guide](https://docs.coralproject.net/talk/configuration/). An example configuration:

```
NODE_ENV=development
TALK_MONGO_URL=mongodb://127.0.0.1:27017/talk
TALK_REDIS_URL=redis://127.0.0.1:6379
TALK_ROOT_URL=http://35.240.160.177:3000
TALK_PORT=3000
TALK_JWT_SECRET=talk2tisaneorsomethinglikethat
TALK_ROOT_URL=http://35.240.160.177:3000/
```
If the `TALK_ROOT_URL` is missing, then your admin pages will crash with the message `Failed to load resource: net::ERR_NAME_NOT_RESOLVED`. Don't forget the forward slash at the end. 

### Creating Users

Run `./bin/cli-users create` from the Talk root folder.

## Tisane API

### Invoking

You need to invoke the POST `/parse` method. The method has a body and an API key passed as a header to `Ocp-Apim-Subscription-Key`. [Read more in the Specs document](https://github.com/tisanelabs/talk-plugin-tisane/blob/master/specs.md#tisane-api-calls).

### Examples of Abuse for Test Purposes

(For `language="en"`)

* `personal_attack`: "you suck", "you're a moron"
* `bigotry`: "Visigoths should not be allowed to drive fancy cars"
* `sexual_advances`: "Do u hv a bf"
* `profanity`: "fck"
* `criminal_activity`: "I'll shoot you"
