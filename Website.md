# Website

```
tcu.tufts.edu
```

# Introduction

The TCU Website, tcu.tufts.edu, should be the centralized resource and information hub for the Tufts Community Union. This website should link to the TCU Box folder and contain hyperlinks to the Constitutions, Bylaws, and any other necessary documents. Additionally, all major updates concerning the TCU should be made available on this website.

## Maintaining Website

The website should be regularly maintained by the Historian/Technician for each branch of the TCU.

- **Maintaining Links Section**: The Links section (tcu.tufts.edu/guides) is a special section to centralize the information, emails, and important links that any member of the TCU might need. All branches of the TCU should take extra care to ensure any link that concerns their branch is being properly maintained.

- **Displaying Bylaws & Contacts**: All branches should take extra care to ensure the Box-linked bylaws are displayed here. 

# Access

## Instructions for Accessing Website

1. https://account.squarespace.com/

2. Enter "TCUSenate@tufts.edu" under `Email address`

<img src="assets/website/login.png" title="" alt="Screenshot 2025-01-02 at 3.19.53 PM.png" width="527">

3. Use the password found in the email OCL sends to the approved users.

## Transitioning Password Each Year

> [!CAUTION]
> The following steps are for the Office for Campus Life only

1. Go to [https://account.squarespace.com/](https://account.squarespace.com/), press the TS logo in the top right of the screen

2. Press `Account and Security`

3. Press `Change password`

4. Find the old password and enter it

5. Go to a online password randomizer, generate a new password, and enter it

6. Send an email to the [Website Password User Access List](#website-password-user-access-list) with the new password.

### Website Password User Access List

*this list is subject to change depending on how the TCU would like to divide up their roles; the Parliamentarian should have access if they wish to be more involved in posting and editing the website for resolutions*

| Senate                    | Treasury                     | Judiciary            | ECOM                 |
| ------------------------- | ---------------------------- | -------------------- | -------------------- |
| President                 | Treasurer                    | Chair                | Chair                |
| Historian                 | Associate Treasurer designee | Historian/Technician | Historian/Technician |
|                           |                              | Optional: Vice Chair | Optional: Vice Chair |
| Chair Outreach            |                              |                      |                      |
| Optional: Parliamentarian |                              |                      |                      |

# Website Layout

## Linked Sections

Linked sections are those that appear in the navigation bar at the top of the menu. Linked sections are generally reserved for the branches of the Government.

Here are how linked sections look on the website:

![](assets/website/linked.png)

Here are how linked sections look on the admin panel:

<img src="assets/website/linkedAdmin.png" title="" alt="" width="230">

## Non-Linked Sections

Non-linked sections are still pages of content on the website; however, they can only be accessed by knowing their hyperlinks, and are not displayed on the navigation bar at the top of the website. Non-linked pages should be used when creating a supplemental or less important webpage.

Here are how non-linked sections look in the admin panel:

<img title="" src="assets/website/nonlinked.png" alt="" width="230">

Here is a list of current non-linked pages:

| Name                               | Link                 | Purpose                                                                                                                  |
| ---------------------------------- | -------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| ECOM Results Archive               | ecom/results-archive | An archive of past election results, maintained by ECOM                                                                  |
| ECOM Voter Guide                   | ecom/voter-guide     | The voter guide that is published during voting season and contains information about each candidate, maintained by ECOM |
| Webmaster Shared Calendar Tutorial | webmaster/calendar   | The Webmaster's guide for adding the official TCU calendars to a calendar manager                                        |

# Management

## Creating a New Page

1. Choose a section for the page. Most often, this will be the section that corresponds to the branch of the Government. Press `Add Page`. Name the page.

<img src="assets/website/A00.png" title="" alt="" width="300">

2. Press the Settings button.

<img src="assets/website/A0.png" title="" alt="" width="300">

3. Choose a URL for the webpage. The URL should always include the section's url and then a simple and short link. For example, a page about resolutions hosted within the Senate's section should be (`senate/resolution`). Enter that into `URL Slug`. **Uncheck `Enable Page` if you are not ready to publish the page.**

<img src="assets/website/A1.png" title="" alt="" width="509">

[VIDEO TUTORIAL](https://tufts.box.com/s/h0urdedvqcolf5b2drwdktlsydwr05lg)

> [!CAUTION]
> If setting up the main page of a section (e.g. the About Senate bar for Senate), then refer to the next section.

### Creating a Section's Main Page

A section's main page refers to the page is the first page that someone should enter when typing in the URL of a section. For example, the `About Senate` page is the first page that a user should enter when they type `tcu.tufts.edu/senate` (or if they click the `Senate` on the navigation bar). The main page and section need to **share the same URL**.

As seen here, when `Section Test` (https://tcu.tufts.edu/section-test/) is pressed, the home page of `Section Test` has a different URL (https://tcu.tufts.edu/section-test/main-page-of-section) then the URL of `Section Test`.

<img src="assets/website/B1.png" title="" alt="" width="482">

<img src="assets/website/B2.png" title="" alt="" width="490"> 

To fix this:

1. Go to the Admin Panel > Press the Settings button for the Section

<img src="assets/website/B3.png" title="" alt="" width="375">

2. **Copy** the URL slug

<img src="assets/website/B4.png" title="" alt="" width="375">

3. Go to the Settings button for the Main Page

<img src="assets/website/B5.png" title="" alt="" width="375">

4. **Select** the entire URL slug

<img title="" src="assets/website/B6.png" alt="" width="375">

5. **Paste** the Section's URL to the box

<img src="assets/website/B7.png" title="" alt="" width="375">

6. Add a slash ("/") at the end of the URL

<img src="assets/website/B8.png" title="" alt="" width="375">

[VIDEO TUTORIAL](https://tufts.box.com/s/63ipxveb20pgs0362fwpsmqyk2mi39nb)

## Redirects

### Navigating to Link Redirect Center

1. Press the Settings button in the bottom left corner

<img src="assets/website/C1.png" title="" alt="" width="140">

2. Press `Developer Tools`

<img title="" src="assets/website/C2.png" alt="" width="450">

3. Press `URL Mappings`

<img src="assets/website/C3.png" title="" alt="" width="450">

4. You will now see the URL mapping screen

<img title="" src="assets/website/C4.png" alt="" width="450">

### Setting up Redirects

[Please refer to this article for a comprehensive guide](https://tuftscommunityunion.squarespace.com/api/auth/sso/help?path=/hc/articles/205815308)

1. Go to a new line

2. Use the format `<original url> -> <new url> 301`

3. Make sure each redirect has its own line

Use the examples already made. For example, if you want `tcu.tufts.edu/hello` to forward to `https://www.example.com`, you would type in `/hello -> https://www.example.com 301`. 

### List of Redirects

| **Website Redirect** | **Redirected Link**                                                  |
| -------------------- | -------------------------------------------------------------------- |
| /webmaster           | https://github.com/Tufts-Community-Union-Webmaster/master-guide/wiki |
| /box                 | https://tufts.box.com/v/tufts-community-union                        |
| /constitution        | https://tufts.box.com/v/tcu-constitution                             |
| /bylaws              | https://tufts.box.com/v/tcu-constitution-bylaws                      |
| /bylaws/tpm          | https://tufts.box.com/v/tcutreasury-tpm                              |
| /bylaws/senate       | https://tufts.box.com/v/tcusenate-bylaws                             |
| /bylaws/judiciary    | https://tufts.box.com/v/tcujudiciary-bylaws                          |
| /bylaws/ecom         | https://tufts.box.com/v/tcuecom-bylaws                               |
| /links/minutes       | https://tufts.box.com/v/tcusenate-minutes                            |
| /links/resolutions   | https://tufts.box.com/v/tcusenate-resolutions                        |

## Announcement Bar

The announcement bar is a red display bar that appears at the top of the entire TCU website. This bar can be used to temporarily display important information. The announcement bar has been used in the past to communicate suspended operations due to a snow emergency, the SJP/CPLT resolution special procedures/results, and voting information/results.

Here is an example of the announcement bar in action:

![](assets/website/D5.png)

Steps to enable the bar:

1. Scroll down to `Utilities`. Press `Website Tools`

<img title="" src="assets/website/D1.png" alt="" width="350">

2. Press `Announcement Bar`

<img src="assets/website/D2.png" title="" alt="" width="350">

3. Press `Enable Announcement Bar`

<img src="assets/website/D3.png" title="" alt="" width="350">

4. Modify the message and optionally add a link

<img src="assets/website/D4.png" title="" alt="" width="350">

5. To disable the announcement bar, select `Enable Announcement Bar` and then press `Disable Announcement Bar`

# Billing

The billing portal is found [here](https://tuftscommunityunion.squarespace.com/config/settings/billing). Make sure someone communicates with CLFO well in advance of the pending bill. Make sure CLFO has the log-in credentials. The money for the website comes out of the TCU Senate's budget `A901910`.

> [!WARNING]
> Make sure someone is the designated point of contact to manage the billing, and make sure this person **proactively** plans to work with CLFO well in advance. Historically, the website always expires and stops working because no one takes responsibility and allows the subscription to lapse.

# Considerations

## Moving to Tufts-Owned Platform
