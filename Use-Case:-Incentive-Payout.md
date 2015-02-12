**Goal:** When an experiment is over, the researcher will want to pay those who have participated. They should be able to check each participant to pay and possibly reduce the default amount to pay them based on the level of their participation. Then they want to save this list of payees and amounts. It could be exported as a csv file. It could be saved internally for another system to query it later. Or, saving the list could cause a call to a payment management system. 

Most likely, this makes sense on the participation stats screen which shows the summary of payment for each participant.
One idea is to put it a payment checkbox and payment amount on the right and add a pay button at the bottom. Also, it would be nice to select all.
<pre>
Participation Stats Report in Paco
-------------------------------------
select_all_checkbox
person_name_1 | overall_participation | pay_checkbox | pay_amt_field_with_default_amt
person_name_2 | overall_participation | pay_checkbox | pay_amt_field_with_default_amt
....
-------------------------------------
pay_selected_button
</pre>