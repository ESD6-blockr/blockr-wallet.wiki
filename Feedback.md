# Feedback
A user has the possibility to view and give feedback. Before a user can view or give feedback they need to be authenticated. To learn more about user authentication click [here](https://github.com/ESD6-blockr/blockr-wallet/wiki/Secure-login).

## Viewing Your Feedback
When a authenticated user browses to the "View your Feedback" page, the system will retrieve and present documents based on the public key from the user. The user then has the possibility to view all feedback received on a document by clicking on the document the user wishes to see. The system will then retrieve the feedback from the selected document by using the document ID and presents an overview of this feedback to the user. 

## Giving Feedback
When a authenticated user browses to the "Give Feedback" page, the system will retrieve and present all available documents to the user. The user is then able to select one of the documents. The system will show a download button to download the document, a feedback field to fill in feedback, and a "Post Feedback" button to submit the filled in feedback. 

## Current Situation vs Ideal Situation
### Current
Currently giving and viewing feedback is mocked in a local .json file. When a document is uploaded to the IPFS network, the document hash is written to this .json file.

In order to upload and download documents from the IPFS network it is required to run an instance of the 'blockr-ipfs-api'. 

### Ideal
#### Viewing Feedback
* User logs in with public/private keypair
* System retrieves owned documents from the blockchain that the user uploaded, based on the public key.
* User selects one of the documents
* System retrieves the feedback of the selected document from the blockchain.
* User can now see his/her gotten feedback for the selected document.

#### Giving Feedback
* User logs in with public/private keypair
* System retrieves documents from the blockchain that the user has been permitted review, based on the public key.
* User selects the document it wants to review and downloads it.
* System downloads the document using the hash and the ipfs network.
* User writes the feedback and presses the button 'Post Feedback'.
* System adds the feedback to the blockchain.

## Future Recommendations
* Currently, users are only able to view feedback they received have on their own documents. It could be practical for users to view feedback they have given.
* At this point in time every user is able to give feedback on all documents. There is no built-in functionality for grouping users together or restricting users to give feedback.