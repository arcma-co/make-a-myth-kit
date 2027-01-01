# The release checklist

A grown-up does the accounts and the clicking. The kid can draw the icon and choose the title.

**Made it on paper?** Draw a cover, write down the rules, and teach a friend to play.

For a game on a screen:

**Get it ready**

- [ ] Play it from start to finish on a phone
- [ ] Check the "Made up, for us to check" list together
- [ ] Draw an icon
- [ ] Choose the name on the title screen
- [ ] Ask your AI for the files:

```text
Get our game ready to put online as a plain website on Cloudflare Workers, from a GitHub repository, with no build step. Include the settings file Cloudflare needs, our icon, and what a phone needs to add the game to its Home Screen. Then walk us through GitHub and Cloudflare one screen at a time, and wait for us after each step.
```

**Save it on GitHub**

- [ ] Make a new repository and set it to private, if you don't have one for the game yet
- [ ] Add the game's files

**Put it online with Cloudflare**

- [ ] Open **Workers & Pages** and choose **Create application**
- [ ] Choose **GitHub**, then pick your repository
- [ ] Leave the build command blank, then choose **Save and Deploy**
- [ ] Look at the web address before you share it. It includes the name of your Cloudflare account, so pick one you're happy for people to see
- [ ] Open the address and play. Anyone who has it can play too, even though the repository is private

**Put it on the phone**

- [ ] iPhone or iPad: open the address in Safari, tap Share, then Add to Home Screen
- [ ] Android: open it in Chrome, open the menu, then Add to Home screen or Install
- [ ] Tap the icon

**Share it**

- [ ] Send the address to someone you'd like to play it

From now on, when you save a new version on GitHub, the game updates itself.
