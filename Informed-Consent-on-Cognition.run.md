## Adding a Consent Information Sheet to Cognition.run

Before you are able to run participants, you will need to add a consent information sheet to Cognition.run that will be displayed before the experiment begins. 

1. Upload the [consent information sheet](https://github.com/complexmemlab/wiki/blob/master/consents/consent_information_sheet_online_CML.jpg) to your Cognition.run task in the source code. <br>_Note: JPG or other image type is recommended; PDFs cannot be embedded in Markdown._
1. Copy the URL from the sidebar.<br>_Tip: Hover over the filename. A download button will appear; right click and copy link location._
1. Return to the main task page and click "Informed Consent":
<img src="https://github.com/complexmemlab/wiki/blob/master/consents/cognition.run_consent.png" width="800">

3. Here, you will be able to display the appropriate consent information sheet using Markdown. Replace the URL in the code below with the correct URL for your task.
```
## Before you begin, please read and acknowledge the consent form.
![Consent information sheet](https://3xphz0voic.cognition.run/consent_information_sheet_online_CML.jpg)
```

And that's it! Cognition.run will automatically display an informed consent page once text is entered into the box.