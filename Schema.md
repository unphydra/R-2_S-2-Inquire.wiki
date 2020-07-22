### Users Table

| **userId** | **name** | **username**     | **email**             |
| ---------- | -------- | ---------------- | --------------------- |
| u00001     | Santhosh | bsanthoshkumar   | santhosh123@gmail.com |
| u00002     | Rivu     | unphydra         | rivu123@gmail.com     |
| u00003     | Sateesh  | sateesh-chandran | sateesh123@gmail.com  |
| u00004     | Ragini   | melodyni         | ragini123@gmail.com   |

### Questions Table

| **id** | **userId** | **title**                                       | **question**                                                                              | **receivedAt**   | **modifiedAt**   | **votes** |
| ------ | ---------- | ----------------------------------------------- | ----------------------------------------------------------------------------------------- | ---------------- | ---------------- | --------- |
| q00001 | u00003     | What is the best db for hosting site in heroku? | I want to host the db                                                                     | 17/8/202011:00am | 17/8/202011:00am | 10        |
| q00002 | u00004     | Taking derivative using np.gradient             | I generate a data of a quantity named as Cl(l,w) a Cl = ...                               | 10/8/202006:00pm | 16/8/202002:00pm | 95        |
| q00003 | u00003     | Image from python to nodejs                     | This is part of the code of a discord bot that I am making.I have this code in node js... | 18/8/202006:00am | 18/8/202006:00am | 59        |

### Answers Table

| **id** | **userId** | **questionId** | **answer**                                         | **receivedAt**   | **modifiedAt**   | **isAccepted** |
| ------ | ---------- | -------------- | -------------------------------------------------- | ---------------- | ---------------- | -------------- |
| a00001 | u00001     | q00001         | Mysql is better                                    | 17/8/202007:00pm | 17/8/202007:00pm | NO             |
| a00002 | u00002     | q00002         | I 0First off, make sure socket.io is operating ... | 18/8/202009:00am | 18/8/202009:00am | Yes            |

### Comments Table

| **id** | **userId** | **responseId** | **comment**                                                                   | **receivedAt**    |
| ------ | ---------- | -------------- | ----------------------------------------------------------------------------- | ----------------- |
| c00001 | u00002     | q00002         | Please make your question more precise. What exactly do you want to know? ... | 14/08/202002:30pm |
| c00002 | u00004     | q00002         | Thanks a lot :) I tried it on sending a text for testing and it works.        | 18/08/202009:00am |

### Tags Table

| **id** | **title** |
| ------ | --------- |
| t00001 | nodejs    |
| t00002 | python    |
| t00003 | heroku    |

### Questions_tags Table

| **questiondId** | **tagId** |
| --------------- | --------- |
| q00003          | t00001    |
| q00003          | t00002    |
| q00001          | t00003    |
| q00002          | t00001    |

### Votes_log Table

| **userId** | **responseId** | **voteType** |
| ---------- | -------------- | ------------ |
| u00004     | q00001         | upvote       |
| u00001     | q00001         | upvote       |
| u00002     | q00003         | downvote     |
| u00003     | q00002         | upvote       |
