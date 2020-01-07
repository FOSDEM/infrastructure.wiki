For FOSDEM 2020, we're experimenting with chat using matrix bridged to irc for #fosdem-video and possibly #fosdem-network. For those who prefer irc, nothing should change. Communication with matrix client users should just work, whether in the channel or in private.

## Usage
If you want to try things out, here's settings and suggested clients:
- matrix server: matrix.org
### Clients
- web: https://riot.im/app/#/room/#freenode_#fosdem-video:matrix.org
- android: https://f-droid.org/packages/im.vector.alpha/
- ncurses: https://matrix.org/docs/projects/client/weechat-matrix/

### Using your irc nick
If you have a Freenode-registered nickname and want to use it from Matrix, you can do it like this:

1. Leave with your nick on IRC
2. On Matrix, open a new chat (with vector.im this is the "+" sign on the bottom left)
3. Invite `@appservice-irc:matrix.org` to the new chat
4. Say `!nick <yournick>`
5. A request for new chat with `NickServ` will pop up
6. Accept it and identify yourself with your Freenode password (`identify <password>`)

## Channel settings
### Enable fuller matrix access to the irc channel:
- Get irc op status:
  <pre>/msg ChanServ  OP #fosdem-video chanopuser</pre>
- Chanopuser accepts bridging request:
<pre>"This integration bridges an IRC channel into a Matrix room. Users in Matrix appear as real users in IRC and vice versa. Bridging must be authorised by a channel operator on the IRC side. PROVIDING A CHANNEL WILL CAUSE A BOT TO JOIN THAT CHANNEL."
<MatrixBridge> @user.name:matrix.org has requested to bridge 'fosdem-video' (https://matrix.to/#/#fosdem-video:matrix.org) with #fosdem-video on this IRC network. Respond with 'yes' or 'y' to allow, or simply ignore 
                        this message to disallow. You have 300 seconds from when this message was sent.
12:25:34 <chanopuser> y
12:25:35 <MatrixBridge> Thanks for your response, bridge request authorised.
</pre>

### Allow unregistered users into the channel
This is a tradeoff for now. Get chanop, then set the access bits so matrix and irc can fully interact:
<pre>
/msg ChanServ  OP #fosdem-video chanopuser
/msg chanserv set #fosdem-volunteers MLOCK -r</pre>

## Useful for using your irc nick on matrix
https://gist.github.com/fstab/ce805d3001600ac147b79d413668770d