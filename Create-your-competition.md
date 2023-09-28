Previous: [Initial configuration](https://github.com/Thomilist/division-result-bridge/wiki/Initial-configuration)

---

# Getting a competition ID

No two competitions on the same server share the same competition ID. It is a unique identifier, which is used every time the competition is referenced: from first creation, through metadata and result uploads, to viewing in the browser. You do not choose the competition ID yourself. Instead, the server assigns you an available one upon request.

Double-check that you have the correct web server address. Then, click the `Create New` button. A small dialog should open:

![The competition creation dialog](https://github.com/Thomilist/division-result-bridge/assets/66553086/c1e8bd87-121f-4a04-9d09-a8e338a32af0)

It presents a single field for you to fill out: the password. You will need this password whenever you wish to modify the competition on the server, such as changing metadata or uploading results. Choose carefully, as it cannot be changed later.

⚠️ **Do note that the password is handled in plain text. At no point is it encrypted - neither in transit nor in storage. The password therefore contributes *nothing* to security, and it is critical - *more so than usual* - that you do *not* reuse a password from a different service. Its *only* purpose is to prevent accidental access to a competition.**

Once a password has been entered, you can request a competition ID from the server. If successful, the server will create a new competition in its database with an available ID and set its password to the one you provided. Then, it returns the new competition's ID to you through a second dialog:

![The competition created dialog](https://github.com/Thomilist/division-result-bridge/assets/66553086/b0b576e4-0861-4896-8c00-aab58625f8aa)

If you lose the ID or password, you will no longer have access to the competition, so if you don't intend to use the competition right away, you should store the ID and password manually so that you can find them again later. However, you probably created the competition for a reason, so go ahead and press the `Use Now` button. The client will then load your new credentials into the main window, erasing any existing competition and division data in the process.

# Defining your competition

Alright, so your competition exists now - and that's about it, really. Not particularly interesting, is it? Let's change that by adding some metadata.

## Competition

Start by providing it with a name and specifying the organiser. These will both be shown to users, so a little attention to detail is in order. Then, choose the date of the competition. Again sticking to [ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html) guidelines, the date is formatted as `yyyy-MM-dd`.

Competitions on the front page of the server will be sorted according the their dates, and when one or more competitions have a date matching the current date of the server, these will populate an additional Live Today list at the top of the front page. Do note that the current date of the server may deviate from the date at the competition location due to time zones and server time configuration. Additionally, unnamed competitions do not appear on the front page.

## Divisions

Head down to the Divisions pane. Right now, it's just empty space, so let's add a new division with the `New` button. A basic division editor should open:

![Division editor](https://github.com/Thomilist/division-result-bridge/assets/66553086/9700b983-c3d2-44da-a6a0-290aea0328aa)

The editor presents three fields. The first is the division ID, and this time, *you* get to decide. For competitions that contain multiple divisions, the ID determines the order of the radio buttons used to select which results to view on the server, with the lowest ID coming first and being selected by default. Division IDs must be unique within a competition.

The second field is another name field, but you should of course provide the name of the *division* rather than the competition this time around.

Finally, the path to the division configuration file should be specified. This is a file with the `.divi` extension, which is created by [Divisionsmatchberegning](https://github.com/AndersKlinting/divisionsmatchberegning): Simply configure the division match with past match results and classes, and save the configuration to disk. Then, use the `...` button in the division editor and navigate to the division configuration file.

⚠️ **Be careful not to change layout settings in the division configurations, as the server-side styling is *only* compatible with the default layout settings. In particular, no stylesheet should be specified, and the `Blå overskrifter` layout *must* be used. It is recommended that you reserve your division configuration files *exclusively* for the `division-result-bridge` client, creating separate copies for *any* other uses such as printing or file exports. The layout settings may be located under a Print menu, but they don't *just* apply to printing!**

Save the division. It should now show up in the table. If you event is host to multiple competitions, keep adding more until they are all represented.

It is not strictly necessary to define the divisions fully right away (the division editor will let you save a division with nothing but the ID), and you can always edit or delete a division later: Simply click on a row in the division table and use the `Edit` and `Delete` buttons. However, any incomplete division will prevent the client from creating and uploading results.

## liveresultat.orientering.se

You may wish to publish class results live as well, and for that, [liveresultat.orientering.se](https://liveresultat.orientering.se/index.php?lang=en) is still the way to go. To reduce the number of links you need to hand out, you can pass the competition ID from your event on [liveresultat.orientering.se](https://liveresultat.orientering.se/index.php?lang=en) to a field in the web server pane. A non-zero value here prompts the server to create a prominent, orange button on the competition page, which links to the class results. As a side note, the link in the field label can be used to open class results as well; it changes when you change the ID.

# Push changes to the server

All that is required to transfer your newly-entered metadata to the server is a single press of the `Update Metadata` button. This will send a request to the server containing all the metadata currently held by the main window. This includes the data specified in the Competition and Divisions panes, as well as the [liveresultat.orientering.se](https://liveresultat.orientering.se/index.php?lang=en) competition ID. Try it! The server should respond back with the new competition metadata wrapped up in JSON syntax. You can then use the `View In Browser` button to have a look at the competition page on the server.

# Visibility

Oh no! Your competition page displays nothing but a disappointing message? To be honest, I knew that would happen, but I led you astray in order to illustrate the visibility setting. There are three visibility levels:

| Setting   | Description                                                 |
| --------- | ----------------------------------------------------------- |
| `PUBLIC`  | Visible on the front page and on the competition page       |
| `HIDDEN`  | Only visible on the competition page (requires direct link) |
| `PRIVATE` | Not visible (default)                                       |

The default setting, `PRIVATE`, means the server will not show your competition page to anyone, even if they're on the right address. On the other hand, the page *does* show up when the visibility is set to `HIDDEN`, but it can only be found with the direct link. Setting it to `PUBLIC` adds to this, making your competition show up on the front page lists as well.

During testing, I like to keep my competition `HIDDEN`. Once I'm satisfied with the configuration, I change it to `PUBLIC` - preferably at least a few days before the competition date, such as when a bulletin containing a link to the competition is published.

The `PRIVATE` setting is included as a conservative starting point. In the absence of a proper delete function, setting your competition to `PRIVATE` fulfills this purpose somewhat, with the added bonus that you can always "undelete" your competition again.

For now, change the visibility setting to `HIDDEN` and press the `Update Metadata` button once more. You should now be able to view your competition page in the browser.

# Save and load configurations



---

Next: []()