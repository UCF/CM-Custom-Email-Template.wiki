## What are these files?

This template repo is a boilerplate set of files for custom HTML email development, for use by UCF Communications and Marketing (specifically, UCF Web Communications/Webcom).  It includes opinionated build steps and a baseline set of styles for rapid development of emails that can't be built using existing WYSIWYG tools.

## Setup

1. **Create a new repo with the project template:**

    Simply [use the repo as a project template](https://github.com/UCF/CM-Custom-Email-Template/generate) in Github to create a new project with, then pull the repo down to your local development environment and follow the setup steps in the README to configure settings and install packages.

    Alternatively, if you don't want to create a new project in Github, you can create a new folder in your local development environment, `cd` to it, and run `git clone --depth=1 git@github.com:UCF/CM-Custom-Email-Template.git .; rm -rf .git`, then proceed with the rest of the setup steps in the README.

2. **Rename** `src/template.html` to something more specific to your campaign, and/or add additional HTML files as needed.
3. **Update the README** to change the project name at the top of the file and add any other unique information relevant to your specific project.

## Things to know / project assumptions

- **Testing:** The developer is responsible for testing generated email HTML in all supported email clients and ensuring the email loads as intended.  The styles provided in this boilerplate should generally work out-of-the-box, but, email clients are notoriously finicky and inconsistent, and rendering behavior can change over time.
- **Address and Subscription Options:** The developer is responsible for ensuring a physical address and an option to unsubscribe/manage email preferences are present at the bottom of the email to satisfy [US CAN-SPAM Act requirements](https://www.ftc.gov/tips-advice/business-center/guidance/can-spam-act-compliance-guide-business).  This boilerplate does not make assumptions about the organization sending the email or the email delivery service powering subscription management/preferences.
- **Fonts:** This boilerplate includes a Sass variable for storing URLs that point to woff and woff2 files for our brand fallback sans-serif font ("UCF-Sans-Serif-Alt").  It's expected that the developer will use existing files in Webcom's S3 "common assets" bucket, or copy the font files from that bucket into a campaign-specific bucket, but the fonts can realistically live anywhere as long as they're public/externally-facing.  However, usage of these fonts isn't required--the Sass variable and `@font-face` declarations in `src/scss/_fonts.scss` can be removed entirely if desired.
- **Images:** Images and other assets should be hosted externally somewhere (such as S3).  This boilerplate makes no assumptions regarding where static assets should be hosted.  The developer is responsible for including these assets using https.