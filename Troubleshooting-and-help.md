So it's all gone wrong huh?

Please read the following sections for how best to proceed:

## Step 1 - Enable debug logging first

Before doing anything else, enable debug logging so you can capture useful diagnostics.

If you are using the Home Assistant Add-on:
- Open the add-on configuration.
- Set `ALEXA_SHOPPING_LIST_DEBUG` to `true`.
- Set `ALEXA_SHOPPING_LIST_DEBUG_LOG_PATH` to a persistent path (for example `/config/debug.log`).
- Restart the add-on.

If you are running with Docker/manual environment variables:
- Set `ALEXA_SHOPPING_LIST_DEBUG=1`
- Set `ALEXA_SHOPPING_LIST_DEBUG_LOG_PATH=/path_to/debug.log`
- Restart the container/process.

Example Docker command:

`docker run -d --restart unless-stopped --name server -p 4000:4000 -v /path_to_config:/config -e ALEXA_SHOPPING_LIST_DEBUG=true -e ALEXA_SHOPPING_LIST_DEBUG_LOG_PATH=/config/debug.log raidolo/ha-alexa-shopping-list-sync:latest`

Example Docker Compose:

```yaml
version: '3.8'

services:
  ha_alexa_shopping_list:
    image: raidolo/ha-alexa-shopping-list-sync:latest
    restart: unless-stopped
    ports:
      - "4000:4000"
    volumes:
      - /path/on/host:/config
    environment:
      - ALEXA_SHOPPING_LIST_DEBUG=true
      - ALEXA_SHOPPING_LIST_DEBUG_LOG_PATH=/config/debug.log
```

Then reproduce the issue and collect both the add-on/container logs and the debug log file.

## Step 2 - Burn it down

Purge everything.

Shutdown and delete the server. 

Delete the container image so it's not cached anywhere on your system. 

Make sure the persisted files for the config and web session are deleted also.

If you have the custom component installed on home assistant, delete that integration and delete the component.

Reboot your system, and go through the setup steps again.

**MAKE SURE YOU MEET THE INSTALLATION REQUIREMENTS**

## Step 3 - Try debugging if you can

If you have some technical skills, you can set up a development environment for the client and server on your PC.

Once you have that, you can run the server in debug mode and collect detailed logs to identify the problem.

You can find instructions for setting up a development environment and debug logging here:

https://github.com/raidolo/home-assistant-alexa-shopping-list/wiki/Development-environment

## Step 4 - Post on the community support discussion board

If you're still stuck, or you don't understand an instruction, make a post on the community discussion board here:

https://github.com/raidolo/home-assistant-alexa-shopping-list/discussions/categories/community-support

## Step 5 - If something is clearly broken or the other steps haven't worked

If you've read all the documentation and been through the setup steps twice, and you're getting an weird error or strange behaviour - then you can go further.

**First** check the issue list to see if there is an open issue already which looks like the problem you have. If you find something similar, post in that existing issue.

Please **DO NOT** just open a new issue effectively just saying "doesnt work" and dump a vague screenshot of an out of context error. Details are needed:

- What OS are you trying to run the server on
- How did you install the server? Is this via the HASS Add-on? Is it the pre-built container? Did you install it manually with python?
- What hardware is this running on? Is this a raspberry pi? Is this mini-pc or desktop-pc? What architecture is the CPU?
- Have you read the requirements and you're sure you meet all of them
- Have you done step 1 in this troubleshooting and just started again and got the same problem?
- What amazon url are you trying to use?
- Describe the steps you personally went through, what system are you running the client on? What messages did it say? What step did you get up to in the whole installation process?

It maybe that some of those questions don't apply to the situation you're experiencing. But please answer as many of them as are relevant to your problem.

And finally, the most important of all, you must describe as well as you can how I or somebody else might be able to replicate the conditions which have lead to your problem.

If the problem can't be replicated, the problem can't be helped. So give every single detail you can about exactly what you did and what happened from start to finish.

