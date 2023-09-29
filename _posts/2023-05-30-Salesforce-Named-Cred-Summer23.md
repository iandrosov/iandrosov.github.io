---
layout: post
title: Using Salesforce Summer'23 Named Credentials for Chat GPT API
date: 2023-05-30 23:45:13 -0400
img: "posts/namecred/safe-secure.png"
description: Using Salesforce Summer'23 Named Credentials for Chat GPT API # Add post description (optional)
fig-caption: # Add figcaption (optional)
tags: [APEX, OpenAI, GPT, LWC]
---

In Summer'23 Salesforce has released an update to Named Credentials feature to make external integrations authentication simpler and more secure. In this article we will explore how to use this feature with API Key authentication. Given all the excitement around [OpenAI](https://openai.com) and ChatGPT, will use it as an example.

At high level will build a Lightning Web Component that can send a prompt to send requests to [OpenAI API](https://platform.openai.com/docs/api-reference/introduction) and render a response. We will use Summer'23 [Named Credentials](https://help.salesforce.com/s/articleView?id=sf.nc_named_creds_and_ext_creds.htm&type=5) to authenticate to [OpenAI](https://openai.com) with API Key.

Things we need to get started

- Salesforce Developer organization
- OpenAI account
- Generated OpenAI API Key

For Salesforce development in this example I will use a basic scratch org. This will also keep my changes in source code tracking.

Temporary free Open AI account will do for this example.

Resources: giving credit to Ross Belmont for sharing his detailed article [named-creds-api-key](https://github.com/rossbelmont/named-creds-api-key) that helped me to connect the dots.
