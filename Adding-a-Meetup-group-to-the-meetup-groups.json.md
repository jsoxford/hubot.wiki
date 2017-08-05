To add a group you can open a PR for this file: https://github.com/jsoxford/hubot/blob/master/meetup-groups.json

Your group will need to be added by its _Meetup group ID_. 

You can find this using the Meetup API console (https://secure.meetup.com/meetup_api/console/?path=/:urlname), and putting the group _slug_ in the `:urlname` field and hitting "Show response". 

![](https://i.imgur.com/jk3YzQE.png)

For example `JSOxford` will give you the id `17778422` in the response. 

![](https://i.imgur.com/J5Veplt.png)

After you've got the ID, take a look at how some of the other groups are added to `meetup-groups.json`, we've got the ID, a friendly name, an associated channel (you might not have any specifically, but for example the "JSOxford" group would use our #jsoxford channel), and aliases for how people refer to the group. 

If you get stuck, @averagemarcus @danielthepope or @omgmog can help!