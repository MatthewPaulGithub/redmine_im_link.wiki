# Redmine IM Link

## Summary

This is my first plugin for Redmine. The purpose of it is to integrate existing large company Instant message apps into Redmine by placing links in the watcher section. I'm at a lot of big companies, where they use Skype for Business, or Slack, or MS Teams, and so I wanted to integrate those IM platforms into redmine. Typically I try to stay 'on ticket' and do updates in redmine itself, but sometimes it's easier to ping someone and ask them for a quick clarification on something or to do a screenshare etc.  So this plugin is an attempt to make that a smoother process.

## Quick Start

The following gives you all the settings for a quick start. I would suggest you start with this, and then adjust the settings as you go along to customize to your needs. The following is a quick setup example for skype for business -

1. Install the Plugin as normal then bounce (no migration needed)
1. Go to Roles and check View im links and optionally View im links footer (this is important - nothing will be displayed if one or both of these permissions are set)
1. Go to Plugin Settings and select the following -
   * Enable Autowatch - checked
   * Enable Author/Assignee - unchecked
   * HTML Footer - blank
   * Popup Window size - 1100,600
   * Link Name - Skype
   * Link URL - sip:%email%
   * Link Type - Default
   * Include Strings - @  (@ = ALL so this will always show the link)
   * Exclude Strings - blank
   * User Custom Field - blank
   * Watcher Link 2 fields - all blank


## General Installation/Setup

### Installation

Installation is standard plugin install. No migration required but you will need to bounce the server.

You *may want to create either one or two custom fields at the user level which you can then populate and use when building the URL (see below). Note that this is NOT required!  If you use something like Skype for business which has a standardized pattern of user names (for example your email addresses) then this would NOT be required. But, if you use something like Slack, where the user id is actually an internally codes string that needs to be included in the link, then you could use this kind of field.

Permissions and Plugin settings are detailed below 

### Permissions

You MUST go and set up one or both permissions to your role(s).  There are two -

* View im links - this is what enables the display of the links after each watcher name - if you don't check this box, none of the code will work!   So, the idea for this is that, for example, you may not want to show users the links, but only display them to support staff. **PLEASE NOTE - if you display the links, these are open to the viewer and so may reveal email addresses etc in the URL!!**

* View im link footer - this is what enables the display of the footer which is built using the html code in the setups. The idea here is that you may want to show this to all users, OR you may just want certain people to see it, such as users and NOT support staff - for example if it's just a generic link to a general IM app.  **PLEASE NOTE - again, since this is an HTML code, note that if you get this wrong, you can royally scr*w up the look and feel of the issue watcher screen - so use with caution!**

### Plugin Settings

There are a LOT of settings so I will list them all out with relevant notes.  In fact, you can do a very minimal set quite easily, but you also have a lot of ability to dynamically build useful links if you want -

* Enable Autowatch - this is a straight rip-off of code done here <a href="https://github.com/mezza/redmine_auto_watch">redmine_auto_watch</a> and it's very useful. Basically the Author, Assignee, and current user will always be added as watchers to the ticket.  If you change the assignee or author, it will add those in too, and will NOT remove the existing author/assignee. So once a person is 'involved' in an issue they (or someone with the responsibility) has to specifically remove them from that ticket. I was using the excellent <a href="https://github.com/anteo/redmine_custom_workflows">redmine_custom_workflows</a> plugin, and you could either have done the same, or I could have made this plugin dependent on the autowatch plugin. BUT I didn't want you, dear user, to have to go install additional code, so instead I added it in here and this checkbox turns it on or off. If you already have this in one of the plugins above, you can just disable it here, OR you may just want to disable it and use the next option below.

* Enable Author/Assignee section - this can generally be used as an _alternative_ to the autowatch functionality. That's to say, some people don't like to use the autowatch because you can end up with a lot of watchers. So that's ok, but this plugin is predicated on adding links after the watcher names in the sidebar. So if you just have the author and assignee and you want to ping them, if you don't have autowatch on, no link!  So to solve that, I added this option which adds a section right underneath the watchers called Author/Assignee, and it then adds in the two names. NOTE that if you use this with autowatch, or if the author/assignee are the same, you're going to get duplication of names. In any case, in this section, the Author comes first, the assignee second, and an icon also indicates which is which.

* HTML For footer - this is optional and ONLY works if you check the permission _view im link footer_ - the idea being that you may want to add buttons or links at the bottom which are either generic or specific to the current user.  An example would be a popup box to a generic messaging screen, or opening a new tab for a different ticketing system or helpdesk (in corporate environments that is quite normal for third party support managed services).   You can add any html you like. NOTE that it comes immediately after either the watcher names or the Author/Assignee names so you can add in text or links if needed. If you want a break start the html with <br>.  You can also use POPUPS and TABS with LINKS or BUTTONS here - see Tips and Tricks section.

* Watcher Link 1 and 2 - you will see TWO sections which are identical in every way, so you can add one or two links after each name. NOTE that NO LINKS will show if you do NOT have the permission 'View im links' checked for your user role.

* Link Name - as it says, a simple link name like Skype or Slack or Teams - that's what the user will see and click. If you leave this BLANK it turns off the link altogether.

* Link URL - this is the link that will be executed when they click the link name. Note that it may be a simple, statis link, or more likely it will be a dynamic link which is built from a combination of hard text and soft variables.  So for example you might use `http://sip:%email%` which would create a Skype for business URL and replace the %email% with the user email for each watcher.  The replacement variables you can use are as follows -

  * %email% - primary email address on the user record
  * %firstname% - user record first name
  * %lastname% - user record last name
  * %username% - user login so could be jdoe or jdoe@domain.com depending on your setups
  * %firstinitial% - first character of user record first name
  * %cf% - contents of custom field for this user as indicated in settings (see below)
  * %subject% - subject of issue
  * %id% - id of issue

Note that the replacements will be done, and that all case is retained and required. So for example %EMAIL% will not work. Also if the contents of %cf% is 'UXXYZ123' that is how it will be rendered in the final link - this can be significant for apps like Slack, where case is sensitive.

* Link Type - This can be Default, New, or Popup as follows -
  * Default - use this for links to Skype, Slack, IM's etc. 
  * New - Opens a new tab or window depending on your browser settings ("_blank")
  * Popup - Pops up a new window independent of the existing one (NOTE - popups must be enabled)

* Include Strings - this would normally be a list of comma separated domains, but in fact it could be any strings, which are then tested for inclusion in the users EMAIL address (i.e. NO other source fields are tested). Note that the case here is NOT sensitive so you can use DOMAIN.COM or domain.com just the same.  A few examples as follows -

  * company.com - just add links for your company domain
  * company.com,supportco.com - add links for your company and for your Managed Services support company
  * mpaul,jblow,dduck - just add links for these 3 specific users only, no-one else
  * @ - add links for all users (because @ is always in the email address that is being tested)

* Exclude Strings - this would normally be a list of email addresses you specifically want to EXCLUDE from adding links. Generally you would use this for non-personal users such as generalized support users or notification accounts.  SOme examples -

  * ap@company.com - don't add a link for this general dept email
  * support@supportco.com,beyonce@music.com - don't add links for the general support email, or for specific people who are too fancy for the users to be pinging them!

* User Custom Field

You can create one or two text fields at the user level if you like, and then you can reference these in your URL string as %cf% - note that this is not required, but it does allow you to create links for users where the pattern is not regular enough to use the other settings, OR if you want to override the generalized pattern to account for specific user anomalies.

To use this field, simply create the custom field as a text field, name it (like 'Slack ID'), then in the plugin select that field for either link 1 or link 2 settings.  NOTE that when you use this field, the include/exclude strings work a bit differently -

* if user custom value is null and the url includes %cf% then do not display link
* if user custom value is not null and the url is null or doesn't include %cf% then display link (overrides standard link)
* if user custom value is not null and the url includes %cf% build the link and substitute as for other values

## Tips and tricks

* Footer html can be anything you like but you can use the following advanced option examples -
  * Button with Popup - `<button onclick="OpenPopup('https://www.google.com',1100,600)">example1</button>`
  * Button with Tab - `<button onclick="OpenTab('https://www.google.com',1100,600)">example2</button>`
  * Link with Tab - `<a href="javascript:void(0)" onclick="OpenTab('https://www.google.com')">Chrome</a>`

## URI linkage notes for specific apps

Various apps use different linkage standards.  A selection are shown here, you would need to adjust for your environment.
 
### Skype for Business

* Link Name - Skype (or whatever you want)
* Link URL - `sip:%email%`
* Link Type - Default
* Include Strings - @ (or yourdomain.com if you just want to display link for your company)

The FIRST time you click the link on your machine, it will ask you what program you want to use.  Choose Skype for Business and check 'always use this program'. From then it will just open automatically.

### Slack

* Link Name - Slack (or whatever you want)
* Link URL - `slack://channel?team=TYYYYYY&id=%cf%`
* Link Type - Default
* Include Strings - @ (or yourdomain.com if you just want to display link for your company)
* User Custom Field - this MUST be set to a User Custom Field you have created and populated with the Slack User ID - see below how to get that. It will then be substituted by user in using the %cf% attribute above.

NOTE - in the link URL slack://channel?team=TYYYYYY&id=%cf% - the team and user ID's are specific to your slack instance. You can find those as follows -

* Team ID - open slack in browser, right click to view source, ctrl-f and look for 'team_id' - it will be something like 'UABC123XX' - you can include that value in the link url as shown above.
* User ID - This is a little more difficult. Open slack in a CHROME browser. Click Fn-F12. Click on the 'select element' pointer at the top left of the panel. Then click the name you want to get the ID for. It will show you the code in the right hand panel and just above the name it will show the 'data-drag-id'. That will have an ID like 'D2KPXGXXX'.  That is the ID you will want to use in your user custom field so that it will then be combined with the link above to build the slack link.
* Email - mailto:%email%?subject=%subject% [#%id%] - opens up your email and sends a side question to the user under your name and if they send back useful info you can forward to the ticket system and add that info.


### MSTeams

* Link Name - MSTeams (or whatever you want)
* Link URL - `sip:%email%`
* Link Type - Default
* Include Strings - @ (or yourdomain.com if you just want to display link for your company)

The FIRST time you click the link on your machine, it will ask you what program you want to use.  Choose MSTEAMS and check 'always use this program'. From then it will just open automatically.