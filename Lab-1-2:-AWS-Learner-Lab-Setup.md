### Deliverable 1: Create SSH Key Pair
* To create your key pair:
  * Navigate to the Amazon EC2 Console from the AWS Console (select EC2 from the Services pane)
  * In the Resources pane or the Navigation pane choose Key Pairs.
    * ![{2A7EEB91-7403-4959-8166-70E3DA6F44B4}](https://github.com/user-attachments/assets/0bd693a2-7be1-449e-a0c9-52cb303b50be)
  * Choose `Create Key Pair`.
    * ![{012410F2-C084-439C-BDFD-0CAED3A5D5BD}](https://github.com/user-attachments/assets/b109c684-2046-4f91-9035-c822ca81005d)
    * For Name, enter a descriptive name for the key pair. Amazon EC2 associates the public key with the name that you specify as the key name. A key name can include up to 255 ASCII characters. It can’t include leading or trailing spaces.
    * For File format, choose the format in which to save the private key. To save the private key in a format that can be used with OpenSSH, choose pem. To save the private key in a format that can be used with PuTTY, choose ppk.
  * Choose `Create Key Pair`.
  * The private key file is automatically downloaded by your browser. The base file name is the name you specified as the name of your key pair, and the file name extension is determined by the file format you chose.
  * Save the private key file in a safe place.
  * ![{3639CABC-998F-4072-8352-3F6BCF1B08BA}](https://github.com/user-attachments/assets/eb0ef26b-0972-422c-a2fc-eea92eb6a6fa)

### Deliverable 2
* Continue working in the Amazon EC2 console 
* From the upper right navigation bar, make sure that the US-East 1 (N. Virginia) Region is selected. Security groups are specific to a Region, so you should select the same Region in which you created your key pair.
* In the navigation pane, choose `Security Groups`.
* Choose `Create security group`.
* ![{07EE34A2-C152-497A-B341-EF6BCE71740C}](https://github.com/user-attachments/assets/5c3c4bbf-d009-4252-90d6-a878fa89bf24)
* ![{4C19BA42-AE73-4DAF-A980-402A7B63240E}](https://github.com/user-attachments/assets/6063e085-2b29-44c3-b14c-1059e3aea9d0)
* ![{C45F9C72-2D1B-4EA6-BC1A-8CFE89685406}](https://github.com/user-attachments/assets/d65f354f-8f22-4039-85eb-8324786bf8fd)

