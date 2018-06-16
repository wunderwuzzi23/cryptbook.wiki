## Online Social Networks and Privacy – Leveraging Cryptography to Gain Control 
By JOHANN REHBERGER 
 
Online Social Networking platforms allow their customers to store and share information. A user might want to store information for themselves or share data with a small group of people, like family and close friends, or potentially everyone in the world. Users store personal information in online social networks and hence privacy aspects become 
relevant. If a user wants to keep certain information private or limited to a small audience, the user should be able to control that.  

If an attacker compromises a social networking account, the attacker is able to read messages and post new information on the user’s behalf. In such a scenario, the attacker is impersonating the user and the user has no privacy control over his or her personal information. 

Furthermore, a user may not trust how a service provider protects their data and may therefore prefer not to store information in clear text with the social network. If the clear text data is leaked, anyone can read it, regardless of whether the leak happened accidentally or through vulnerability in the service. 

Encryption and signing techniques can enable advanced use scenarios for online social networking platforms to secure content. Social networks provide programmatic interfaces to query and post information. This opens up the avenue for social network client applications that encrypt and sign data before submitting such data to the social network. 
The main goal of this project is to research the privacy aspects of social networking platforms (in particular Facebook) and provide mitigation techniques that will help end users protect their data beyond what social networks currently provide.  

In particular, a mobile phone application, codenamed “Project Cryptbook” is discussed and implemented that allows users to encrypt information before posting the information to the social network. Even if the data accidentally becomes accessible to a third party, the third party will not be able to decrypt such data without the correct decryption key. Additionally the prototype allows seamless decryption of the encrypted information to provide access to the intended recipient. 

![](https://github.com/wunderwuzzi23/cryptbook/blob/master/screenshot.PNG)

ONLINE SOCIAL NETWORKS AND PRIVACY – LEVERAGING CRYPTOGRAPHY TO GAIN CONTROL 
By JOHANN REHBERGER 
A DISSERTATION 
Submitted to   The University of Liverpool in partial fulfillment of the requirements for the degree of MASTER OF SCIENCE 
26/11/2011