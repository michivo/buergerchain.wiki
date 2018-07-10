Voter registration is a rather complex process. The following requirements and constraints are relevant in the registration process:
* The voters must provide a proof of identity during the registration process
* The voting administrator may decide who is authorized to vote and who is not based on the proof of identity
* Each voter may cast their vote no more than once per question
* Ther may be many questions in one voting process

As a result, the registration and vote casting consist of a number of steps. Three parties are involved in this process: 
1. The voting administrator and their voting administration application, implemented as an  ASP.NET application, running in Google's App Engine flexible.
2. The voting token store, implemented as a Python application, running in Google's App Engine Standard.
3. The voter and their voting application, implemented in JavaScript, running in the voter's browser.

Registration consits of the following steps:
1. The voting administration sends out a registration link for a specific voting.
2. The voter clicks on the link. The voter must choose a voter ID (VID) and a password. The voting application generates a list of random, blinded voting tokens. The blinding factors used by the voter are encrypted with a key generated using the VID and password. The list is signed by the voter, e.g. using their Bürgerkarte. The voting application sends those blinded tokens to the voting authority together with the voter ID encrypted with the voting token store's public key. The voter must remember their VID.
3. The voting administration application checks the voter's signature, signs each of the blinded tokens and sends this list, together with a registration ID (RID) and the encrypted VID to the voting token store. The voting administration application stores the voter's identity (which is not the VID mentioned above, but for example the full name proven e.g. with the Bürgerkarte) and the RID.
4. The voting token store stores the voting registration.
5. The voting administrator later checks if the voter is authorized to participate in the voting. If that is the case the voting administrator informs the voting token store to unlock the tokens associated with the voter's RID.
6. The voting token store stores that all tokens associated with the RID are unlocked for the voting, it deletes the information that these tokens were associated with the given RID.
Registration is now complete.