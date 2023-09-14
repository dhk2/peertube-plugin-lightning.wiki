PeerTube Sysops with the Lightning Plug In can enable users of the instance to authorize their Alby wallet and boost creators directly in any browser.

First You will need to get an API client ID and secret key.
    
- Go to [getalby desktop](https://getalby.com/user)
- Log into your Getalby wallet if you aren't already.
- Click settings up at the top
- Scroll down and click the Developer Portal link

![image](https://github.com/dhk2/peertube-plugin-lightning/assets/10343429/cecab743-1a51-4fd7-a86d-7b4a95c98d65)    
- Scroll down and click the oauth clients link

![image](https://github.com/dhk2/peertube-plugin-lightning/assets/10343429/8916a969-d1a6-4a37-9306-2f683fc9ec42)    
-  Click create    

![image](https://github.com/dhk2/peertube-plugin-lightning/assets/10343429/48740014-e8eb-487a-bf33-8cd68b4433bf)
- Fill in the required information
![image](https://github.com/dhk2/peertube-plugin-lightning/assets/10343429/660c9fe1-2099-4cb7-ab5a-de2118abcac6)   

  Name: The name of the PeerTube instance    
  Application URL: The address of the peertube instance    
  Callback URL: This is the address of the instance plus "/plugins/lightning/router/callback"    
  Logo: This is an image that Alby will show the user when they are authorizing their account    

- Click the create button
- Make a note of the Client ID and the Client secret provided

- Go to the PeerTube instance
- Click the Administrator button on the left side
- Click Plugins/Themes tab at the top
- Click Settings button for the Lightning plugin    

![image](https://github.com/dhk2/peertube-plugin-lightning/assets/10343429/d384f700-c509-4f4b-8095-f2774a4ac38a)

- fill in the Alby Api Client ID and Alby API client secret using the values provided by Alby    

![image](https://github.com/dhk2/peertube-plugin-lightning/assets/10343429/47c96f76-6b34-4471-9566-f8eb7145d8db)

- Checking the enable alby login box will allow users to login directly with their alby account making for a much smoother user experience    

![image](https://github.com/dhk2/peertube-plugin-lightning/assets/10343429/71c46a3a-94bb-4d55-bb81-d2eaf1c2e40a)

- Click update button    

![image](https://github.com/dhk2/peertube-plugin-lightning/assets/10343429/6ee3bd95-09bc-474f-a5ef-cfa60764ec4d)



