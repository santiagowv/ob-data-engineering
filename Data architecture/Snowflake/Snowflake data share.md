Objects like <span style="color:rgb(216, 203, 251)">tables and views from one account can be shared with other Snowflake accounts</span> without recreating the data.
- **Producer account:** the account that shares the data.
- **Consumer account:** the account that consumes the data.
# Types of data sharing
## Direct share
It's a type of data sharing in which <span style="color:rgb(216, 203, 251)">we can share objects like tables and views from one account to another account in the same region</span>. It's the most extensively used type of share.
## Listing
It's a <span style="color:rgb(216, 203, 251)">data product that we can create in our account and publish it for sale</span> for free on the Snowflake marketplace.
## Data exchange
It's a <span style="color:rgb(216, 203, 251)">data hub for securely collaborating around data with a selected group of members</span> we invite.
![[Pasted image 20261128133822.png|371]]
# SFTP data sharing disadvantages
- <span style="color:rgb(216, 203, 251)">File transfer</span> between can fail.
- <span style="color:rgb(216, 203, 251)">Security and hacking</span> risk.
- <span style="color:rgb(216, 203, 251)">Slow transfer rate for large files</span>.
- <span style="color:rgb(216, 203, 251)">File transfers need to be scheduled</span>, monitored and errors need to be fixed.
# Advantages of Snowflake data sharing
- Snowflake <span style="color:rgb(216, 203, 251)">data sharing is instantaneous</span>.
- Size of the <span style="color:rgb(216, 203, 251)">data has no impact on the performance of the data sharing</span> activity.
- Saving of time as <span style="color:rgb(216, 203, 251)">data sharing is much faster and does not consume ongoing maintenance</span> time.