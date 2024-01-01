**Cracking a key and Key Length:**
* You can set the key length in the config.php. The smallest key Value I would recomend it 7 you would have 78,364,164,096 keys and it would take 3 years to crack.
* If you want the extra peace of mine you can go to a key length of 8 and have 2,821,109,907,456 keys and it would take 117 years to crack. 

* In this repo I wrote a simple program to crack a key if you know a working HWID and Product ID and how long the key is. It will generate a random key and check it. You can change how many different Instances there is. It is smart enough not to reuse a key. If you want to give it a try to either stress test your server or try to crack a key on your own server. This program is by no means fast but it is a good example of how it could be cracked.

 NOTE: I am not the best with math this all could be wrong. From my real world testing of a key length of 3 my math seems to work. 
* Each key is a 40 Character long value of all letters a-z and all numbers 0-9. That gives us 36 different possablitays. To find how many possablitys we use an exponent. You put the the number of possablitays to the power of how many Character you are trying to find. So for 40 Character it is 36^40 witch is 178689910246017054531432477289437798228285773001601743140683776.
 
* From my testing on a vps with 4gb of ram 2 cores of an AMD EPYC 7282. I was able to handle around 760 key checks per second.

* So assuming 760 key checked per second it would take around 235118302955285598067674312222944471353007596054739135711426 seconds to find a working key. (178689910246017054531432477289437798228285773001601743140683776/760)

* That is arould 7455552478287848746438175806156280801401813674998 millenniums (1000 Years) so it is almost inpossable to crack a key

* Now rember the chance would decreace with the more keys you have. 

* Below is a table of how long it takes to crack each lenght of key assuming 760 attepts per second.
  
| Key Length | Time to crack                                 |
|---|----------------------------------------------------|
| 40| 7455552478287848746438175806156280801401813674998 millenniums|
| 35| 123301206914223395678902793623930853530440 millenniums|
| 30| 2039176529275200000722764304194312 millenniums|
| 25| 33724251543130493331061059 millenniums|
| 20| 557737462066899903 millenniums|
| 15| 9223957904 millenniums |
| 10| 152 millenniums|
| 9 | 4 millenniums|
| 8 | 117 years|
| 7 | 3 years|
| 6 | 33 days|
| 5 | 22 hours|
| 4 | 36 minutes|
| 3 | 1 minutes|
| 2 | 1 seconds|
| 1 | 0 seconds|