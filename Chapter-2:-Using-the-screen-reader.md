# Using the screen reader

Although as mentioned at the top, the screen reader is not the only concern when it comes to accessibility, testing via the screen reader is still a very useful tool when testing your site for accessibility, as it's often likely to catch many accessibility errors.

As well as this, unlike many other tools with which people interact with a website, it's often unintuitive to use for people who have never used a screen reader. At the same time, most operating systems come with a screen reader already bundled and ready to use, so it's possible to test without installing any extra software.

To this end, it's worth talking about how to use a screen reader, what a screen reader can do, and how that might affect how we implement the structure of our web page.

As the exact specifics of how a screen reader work varies from operating system and software, it's not possible here to give a general guide on using all screen readers, instead it's worth taking some time to find out what screen reader is installed on your operating system, and finding a guide on how to use it. Some examples:

- Linux: Many distros come with [Orca](https://help.gnome.org/users/orca/stable/) screen reader installed
- Mac OS: comes with [VoiceOver](https://support.apple.com/en-gb/guide/voiceover/welcome/mac) installed
- Windows: comes with [Narrator](https://support.microsoft.com/en-us/windows/complete-guide-to-narrator-e4397a0d-ef4f-b386-d8ae-c172f109bdb1) installed. [NVDA](https://download.nvaccess.org/documentation/userGuide.html) is also free and open source

## Activating the screen reader

How to activate your screen reader will vary by operating system and software, but usually in the operating system settings there will be a section on accessibility, where it's possible to activate the screen reader.

## Speed settings

A frequent user of a screen reader may often turn the speech speed settings up very high, in order to navigate pages more quickly. Conversely, as a developer, it's possible to decrease the speed settings of your screen reader so it's more easy to use.

## Navigating through the page

### Step for step navigation

Using your screen readers navigation controls, you can visit different elements on the page and here how they're announced. Note that the screen reader won't only announce text content (or aria-labels) but also:

- additional descriptions of elements (provided by title, aria-described, or aria-describedby)
- element role (e.g. image, button, list)
- for list or table contents, the amount of items in the list/table
- aria properties (e.g. expanded, pressed etc.)

Your screen reader may also give hints on how to interact with the items, such as how to press a button.

### Quicker page navigation

Screen readers will typically also have options to navigate a page by listing parts of the page that can be jumped to, such as:

- headings
- landmarks (main, heading, footer)
- links
- form controls

Clicking on one of these items will jump the user to this part of the page
