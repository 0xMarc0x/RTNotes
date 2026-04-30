# Including Images in Phishing Emails

There are three primary methods for including emails in images via <img> tags

- src pointing to external images
- src is a data URI containing images stored in base64
- src is a Content-ID (CID) value referring to an attached image

External images are the easiest to use option and can also be used to track when user's open the email. However many email clients do not automatically retrieve or display external images by default. Data URIs should be avoided as they are not fully supported by all email clients. The preferred approach for including images in an email is the use of CIDs as it has the widest support in email clients and does not require images to be hosted externally.

CIDs work by specifying a filename in the src of an <img> like the following:

```
<img src="cid:image001.jpg">
```

If you then name the image as image001.jpg and attach it the email client will display the image inline in the email. The link between the src value and the attachment is performed by the filename which must be identical in both values to work.

# References

- <https://sendgrid.com/blog/embedding-images-emails-facts/>
- <https://marketingland.com/embedding-images-email-consider-3-techniques-228814>
- <https://www.paperstreet.com/blog/email-marketing-embeded-images-cid-what-a-mess/>