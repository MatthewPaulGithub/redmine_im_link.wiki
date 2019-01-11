# Redmine IM Link

## Summary

This is my first plugin for Redmine. I love redmine, I think it's basically the best project management/team collaboration tool out there, and I use it in my work as an oracle consultant. But, I'm at a lot of big companies, where they use Skype for Business, or Slack, or MS Teams, and so I wanted to integrate those IM platforms into redmine. Typically I try to stay 'on ticket' and do updates in redmine itself, but sometimes it's easier to ping someone and ask them for a quick clarification on something or to do a screenshare etc.  So this plugin is an attempt to do that.

## General Installation/Setup

### Installation

Installation is standard plugin install. No migration required but you might want to bounce the server just to be sure.

### Permissions

You MUST go and set up one or both permissions to your role(s).  There are two -

* View im links - this is what enables the display of the links after each watcher name - if you don't check this box, none of the code will work!   So, the idea for this is that, for example, you may not want to show users the links, but only display them to support staff. **PLEASE NOTE - if you display the links, these are open to the viewer and so may reveal email addresses etc in the URL!!**

* View im link footer - this is what enables the display of the footer which is built using the html code in the setups. The idea here is that you may want to show this to all users, OR you may just want certain people to see it, such as users and NOT support staff - for example if it's just a generic link to a general IM app.  **PLEASE NOTE - again, since this is an HTML code, note that if you get this wrong, you can royally scr*w up the look and feel of the issue watcher screen - so use with caution!**

### Plugin Settings

There are a LOT of settings so I will list them all out with relevant notes.  In fact, you can do a very minimal set quite easily, but you also have a lot of ability to dynamically build useful links if you want -

* Enable Autowatch - this is a straight rip-off of code done here https://github.com/mezza/redmine_auto_watch and it's very useful. Basically the Author, Assignee, and current user will always be added as watchers to the ticket.  If you change the assignee or author, it will add those in too, and will NOT remove the existing author/assignee. So once a person is 'involved' in an issue they (or someone with the responsibility) has to specifically remove them from that ticket. I was using the excellent <a href="https://github.com/anteo/redmine_custom_workflows">redmine_custom_workflows</a> plugin, and you could either have done the same, or I could have made this plugin dependent on the autowatch plugin. BUT I didn't want you, dear user, to have to go install additional code, so instead I added it in here and this checkbox turns it on or off. If you already have this in one of the plugins above, you can just disable it here, OR you may just want to disable it and use the next option below.



## Tips and tricks

<button onclick="PopupCenter('https://www.google.com/chrome/browser/desktop/index.html','Chrome',1100,600)">Chrome</button>

<a href="javascript:void(0)" onclick="PopupCenter('https://www.google.com/chrome/browser/desktop/index.html','Chrome',1100,600)">Chrome</a>

slack://user?team={TEAM_ID}&id={USER_ID}


