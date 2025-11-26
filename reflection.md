Step 1:
I first generated the SHA256 hash of my student ID (STU004) and used the first 8 characters as my search key. 
Computed my hash:
pooja@hp-pavilion-plus-laptop-14:~/7th_sem/Growth_AXL$ echo -n "STU004" | sha256sum
9d048afbff9b552b1f6eec6ee15c9cf56c6e0af1ee4b85bcc9b6468e8abfc86b  -
FLAG2 = FLAG2{9D048AFB}

Step 2:
Then I filtered the books with rating_number = 1234 and average_rating = 5.0, and scanned all their reviews to find the one containing my hash.
--Fake review
title: Top Recommendation
text: "incredible 9D048AFB amazing book"
asin: 0006473113
 The review that contained my hash pointed me to the correct book, and from that book’s title I derived the first 8 letters and computed its SHA256 value for FLAG1.
 using this got title, books[books["parent_asin"] == "0006473113"]["title"]
got,
--book tite
9085    The Thief of Always
Name: title, dtype: object
the first 8 letters = TheThief
pooja@hp-pavilion-plus-laptop-14:~/7th_sem/Growth_AXL$ echo -n "TheThief" | sha256sum
1126221c838ce138c76a5445d56dc7ddf3b4464f5892e268b2c24f2260ae0ac8  -
this is FLAG1

Step 3:
I collected all reviews for my book and removed the fake one that contained my hash.
I created labels to mark suspicious reviews (short or overly positive) and genuine reviews (longer and detailed).
I converted all review texts into numerical features using TF-IDF.
I trained a Logistic Regression model to learn which words make a review look suspicious or genuine.
I used SHAP to interpret the model and identify the top words that reduce suspicion the most.
I combined those top 3 words with my ID, hashed them using SHA256, and used the first 10 characters to form FLAG3 and got below,
pooja@hp-pavilion-plus-laptop-14:~/7th_sem/Growth_AXL$ echo -n "epicbestyeah004" | sha256sum
09f76ea589d15f92c8a222768223e17c90aec639618173f5e9510d9bc2e59469  -

FLAG3 = FLAG3{09f76ea589}