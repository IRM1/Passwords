[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-24ddc0f5d75046c5622901739e7c5dd533143b0c8e959d652212380cedb1ea36.svg)](https://classroom.github.com/a/ftQtDLMr)
[![Open in Codespaces](https://classroom.github.com/assets/launch-codespace-7f7980b617ed060a017424585567c406b6ee15c891e84e1186181d67ecf80aa0.svg)](https://classroom.github.com/open-in-codespaces?assignment_repo_id=13546519)
# CEG 3400 - Lab 2 - Password cracking

Name: 

---

## Task 1 - `hashcat`

* Describe what the `-a 0` flag does when used with `hashcat`.  Be verbose and explain its greatest strength and weakness.
* **ANSWER:** The -a 0 flag in Hashcat is a command option that specifies the attack mode to be used for attempting to crack
 passwords. In the context of this flag, -a 0 denotes the "Straight" attack mode. This mode uses a pre-compiled list of
 potential passwords. In Straight attack mode, Hashcat operates by taking each entry from the wordlist and computing
its hash, then comparing this hash against the target hashes it aims to crack.If they match hashcat shows
 what the password was.

  The advantage of this mode is it's quick and works well for simple pass  words, especially those that people pick from common
  words or phrases. It's faster than trying every possible password combi  nation, which is what happens in a brute-force attack.
  So, if someone uses a password that's easy to guess or found in a dictionary, this method can crack it quickly.
  The disadvantage of this method is that it doesn't do well against complicated passwords. If a password includes a mix of
  unusual characters, numbers, and both upper and lower case letters, and doesn't form a regular word, this mode might not
  crack it. That's because it relies on a list of guessed passwords and complex passwords are less likely to be on that list.
  So, while it's great for simple passwords, it's not the best choice for cracking more complex ones.
 
* How many passwords were you able to crack using `hashcat` with the `500_passwords.txt`?
* **ANSWER:** 22

* Describe what would be needed to crack all hashes in the `/data/sha512.hashes` file.
* **ANSWER:** To crack all files in sha512 we need all the possible  passwords in the dictornary we are using to attack
 the passwords

* What is the difference between our two hash files in `/data`?
* **ANSWER:** Both files contain hashes, but they are hashed using different hashing algorithms. For example, SHA-512 is hashed using SHA-512, and yescrypt is hashed using yescrypt.

* What benefit would `john` bring us when trying to crack *all* of the hashes provided (both the yescrypt and sha512 hashes)?
* **ANSWER:** John can crack hashes that were compiled using different hashing algorithms, such as yescrypt and SHA-512. Therefore, you can use John to crack both types of password hashes.

---

## Task 2 - `john`

* How many passwords were you able to crack using `john` with the `500_passwords.txt`?
* **ANSWER:** 23

* What would be the maximum number of hashes `john` would compute assuming a 
  stragiht dictionary attack, `500_passwords.txt`, and the list of yescrypt hashes?
* **ANSWER:** 31000s

---

## Task 3 - Choose your own task:

Choose ***one*** of the following tasks and document your progress ***well***.

2. Crack one `sha512.hashes` hash with `500_passwords.txt` using a rule based attack.
3. Crack one `sha512.hases` hash with `rockyou.txt` that was not found using `500_passwords.txt` (this one is possilbe within the time limit)
   * `rockyou.txt` can be downloaded with: `wget https://github.com/mkijowski/passwords/raw/master/dictionaries/rockyou.txt.gz`
   * Do ***NOT*** include `rockyou.txt` or `rockyou.txt.gz` anywhere in this repository.  I will deduct many points for doing so...

For whichever you chose write a report below documenting the following:

* Which task you chose.
* **ANSWER:** I choose task 3

* Your research (relevant links) and an overview of your testing.
* **ANSWER:** First, I had to download the rockyou.txt file from the provided link. Then, I used 
the `gunzip rockyou.txt.gz` command to decompress the rockyou.txt file. After 
decompression, I ran the following command to start cracking the passwords: 
`hashcat -m 1800 -a 0 /home/muhammad10/ceg-3400-lab-2-passwords-IRM1/data/sha512.hashes 
/home/muhammad10/ceg-3400-lab-2-passwords-IRM1/rockyou.txt`.

* Your final successful attempt (or why you think your attempt failed).
* **ANSWER:** My first attempt was succesfull it started to crack passwords
 
* An estimate of the total number of hashes computed to complete this task.
* **ANSWER** I let it run until it computed 8 hashes, but the first password that it cracked
was password123, which was not in the `500_passwords.txt`. However, there were
other passwords as well that were not in `500_passwords.txt`, like hello123,
applepie, pizza, coolbeans.

* Each of the tasks above crack a hash that was not previously found.  Give a detailed description of how and why it was not found 
  previously and what your attack did differently.
* **ANSWER:** First, we started off with Hashcat, using a word list of 500 words. The limitation
here was clear: if a password hash corresponded to a password not in our 500-word
list, Hashcat wouldn't be able to crack it. The main issue was that the 500-word
bank was too small.

  Next, we switched to another tool, John the Ripper. It's kind of smarter because
  it doesn't just use the words in the dictionary; it also mixes them up a bit – like
  changing 'hello' to 'HeLlO' or 'hello123'. This helped us break some passwords
  that we couldn't crack before, mainly because it could guess slightly more complex
  ones that were still based on the dictionary words. However, the limitation was
  essentially the same as in the first task.

  Finally, we overcame the limitations we faced in the previous two tasks by using a
  bigger dictionary. This meant we had tons more words to try. This was key because
  the more words you have to guess from, the better your chances are of finding the
  passwords. Therefore, we managed to crack those tough passwords that the smaller
  dictionary couldn't handle.

  In conclusion, each step had its own limits. The first was too simple with too few
  words to guess from. The second was smarter but still limited by the words it knew.
  The last step worked the best because it had a massive list of words, and that's why
  we could crack more passwords with it.


---

## Task 3 report

---

## Bonus points (20 lab points)

My testing shows using `hashcat` with `rockyou.txt` takes between 10 and 20 days to run on an Intel core i7 
processor (17 days 10 hours by my last attempt).  Finish a run before this lab is due. 

Submit a `BONUS.md` file with a count of how many passwords and a brief writeup of how you accomplished this task.
You may work in a team of 3 students on the bonus (and only the bonus).  Each student needs to submit their own 
writeup and potfile with all found passwords. 

