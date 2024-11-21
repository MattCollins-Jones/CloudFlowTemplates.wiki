# Bluesky

Bluesky is a social media platform, allowing people to post short messages with links and images. You can download the solution files from the [repository](https://github.com/MattCollins-Jones/CloudFlowTemplates/releases) and installation instructions are [here](https://github.com/MattCollins-Jones/CloudFlowTemplates).

![image](https://github.com/user-attachments/assets/71200b18-3e79-4211-adcf-6313af53e07e)


## Flow - Bluesky Post text only
This template shows how to post to Bluesky with text only. The manual trigger is there for demo purposes, you can remove this and replace it with another trigger such as triggering from a Canvas App.

It is broken down with Compose blocks to make it easier to update, these can be replaced with the content written directly to the HTTP actions.

![{7EC8E1DC-81A5-4472-A254-B1FA923ABDDD}](https://github.com/user-attachments/assets/81e8251c-4fd1-4a2a-bd7e-4d95b281d66c)

To use this flow you must update the action "HTTP - Create Bearer Token" and add in the username and App Password for the account you will be posting from. You can find additional details about getting App Passwords here.


![Screenshot 2024-11-13 165043](https://github.com/user-attachments/assets/37c4c08d-ee04-4e87-a5c1-43f778067854)

The output of the Bearer token request is parsed in the "Parse JSON - Bearer" step and these are used in the "HTTP - Post to Bluesky". This is all configured with the steps before so this does not need updating. However, if you are changing the flow to not use the compose step(s), you can update the message directly in the JSON here, in the "Text" property.

![{99EEAC78-F863-4160-ACE3-3543BC916872}](https://github.com/user-attachments/assets/9f4ff4c6-faf9-428a-9674-92e14dca3f8e)

## BlueSky Post with Link
This template shows how to post to Bluesky with text and a link. The manual trigger is there for demo purposes, you can remove this and replace it with another trigger such as triggering it from a new YouTube video being published or a blog article.

It is broken down with Compose blocks to make it easier to update, these can be replaced with the content written directly to the HTTP actions.

![{5F49BF72-B8A3-4711-8EE0-E9C71DE9CD1B}](https://github.com/user-attachments/assets/d0f03fa2-8d9d-4f71-9c9a-7964e4ce27f5)

The following 3 Compose blocks detail the full text to post, the URL to post and the text to replace with the URL. Bluesky supports hyperlinks, so you can either provide the text you want to add the URL to, or you can provide the full URL again and it will hyperlink the full URL.

![image](https://github.com/user-attachments/assets/21f40b6d-861f-497a-9512-fc246af5f7c6)

The StartIndexURL compose block contains a formula to find the starting position of text to hyperlink


![image](https://github.com/user-attachments/assets/7591df81-dbd8-4d67-8ea3-27cb1140bafd)

The EndIndexURL compose block contains a formula to find the end position of the text to hyperlink. Both this and the Start Index are used by the API call to place the URL in the correct place.


![image](https://github.com/user-attachments/assets/8e58dd2d-e84e-4a3d-982d-f7ce7e3f354a)

This is the complete API syntax for posting with a URL.


![{DF7F4247-9FE5-46C0-8F6C-D9D454292C65}](https://github.com/user-attachments/assets/1078cd99-2fa5-475c-87dd-7fec57bfc372)


## BlueSky Post with image and alt text
This template shows how to post to Bluesky with text, an image with alt text. The manual trigger is there for demo purposes, you can remove this and replace it with another trigger such as triggering it from a list of data.

![image](https://github.com/user-attachments/assets/d0ea0ca2-1f2b-4729-84e6-c8289149c9ff)

To upload an image you need to upload it to Bluesky as a "blob". In this template, it takes the file content from a OneDrive for Business file/image, but this could be a SharePoint document library or other sources. Pass the file content to the API call in the model and change the content type in the header to be the content type of the file.

![image](https://github.com/user-attachments/assets/bdb3367b-263f-4ec0-84fb-ed460aff11d7)

Parsing the response from the "blob" API call gives you access to all the data required for using this "blob" for a post.

![image](https://github.com/user-attachments/assets/56093d7a-d27d-4278-bb24-e84a7e3cdf45)

The API call for the post accounts for multiple images as it's an array. In this instance, the template just has a single image, but you can combine multiple images for this array in the same format.

![image](https://github.com/user-attachments/assets/15ac63d7-40b7-4b83-ab6e-90815f8ec7ac)




