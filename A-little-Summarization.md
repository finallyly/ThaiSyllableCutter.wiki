*training data random sample 10w words less than 20 unicode from thai wiki, use the thai word checker to give grammar parse results<br>
*test data, one is also from thai wiki, the other is a third party dictionary, we sample the data to guarantee that no words existed in training data, also we constrain words'length in 20 unicodes<br>
* the accuracy in 3party dictionary test set is 99.55%<br>
* error occurs  when the word contains "."(abbreviations)<br>
* there are only two error cases where "." does not appear<br>
*จ,ั,๊,ว,ะ co,help20,ton,co,help2  B,M,M,M,E B,M,E,B,E<br>
* ข,า#ว#จ,ั,๊,ว,ะ co,vo1#co#co,help20,ton,co,help2  B,E#S#B,M,M,M,E B,E#S#B,M,E,B,E<br>