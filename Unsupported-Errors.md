This page contains a list of things that you should never do while using EtherMarket. If you disregard this page and do these anyway, I will do my best to help you, but you may create a problem that is difficult to fix. I've provided known fixes to these problems here as well.
## Use WorldEdit on a ShopSign
EtherMarket is built to perform checks on signs that have a header that matches

## Change the sign-header in the config after shops have been created

## Manually modify database entries

## Generic Fix
If you are experiencing problems, you likely have two entries in your database for the same block location. EtherMarket looks up shops by their location, so having duplicate entries can cause unexpected results. To fix this, you simply need to remove all the shop entries for that location from the database, then make the shop again. The below image shows two conflicting entries:
![](http://i.imgur.com/LPH3u9Z.png)
In this situation, you may want to keep one of the shops. You can delete all but the entry that you want, but it has potential to create problems, so your best option is to delete all shops at that location and destroy the sign, then make the shop over again.