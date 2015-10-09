# About the project

## objectives

to know exisitence of the market and key needs about my ideas,

  1. prepare prototype services to explain ideas cleary
  2. set meetings with private schools and have discussions
  3. Sound how much they are wiiling to pay for the service.

# Hypothesis

## Potential needs

   1. It would be grateful if students ask questions anytime from their mobile phone with reasonable costs for their parents.
   2. It would be grateful if prep schools have opportunities to provide service for follow-ups outside the class.
   3. It would be grateful if publishers of the textbooks have opportunities to provide service for tutoring of their books.

If so, my ideas are to provide mobile-friendly online tutoring system to prep schools and publishers.


## Ideas to solve

1. Prep schools / publishers issue virtual coupons to students and prepare tutors
2. Students can post any questions using their built-in camera on their smart phones.
3. tutors apply for roles of answering each questins.Students can select who answer the question.
4. Chat room for the tutor and the student is created automatically.
5. Tutoring is provided using photo post and text chat, but Student can select video chat for communication	
6. number of questions and duration of the communication are recorded.Data can be used for billing.


# Requirements for the prototype

## student page
1. log-in pages for user(mobile)
2. my page(links for function 3-5
3. Create post
4. Check status for each post
5. redeem voucher(button only)

## teacher page
1. log-in pages for user(mobile)
2. my page(links for function 3-5)
3. apply to post
4. Check status for each posts
5. answer history

## Data model
1. user
	* id
	* email
		* validates unique
	* Name
	* password_digest
	* models:
		* has_many: posts
		* has_many: assignment
		* has_many: usercourse
		* has_many: userrole
2. post
	* id
	* user_id
	* qtext
	* models: 
		* belongs_to: user
		* has_many: assignment
3. assignment
	* id
	* post_id
	* user_id
	* assigntext
	* roomurl
	* starttime
	* endtime
 	* activeflag
	* models:
		* belongs_to: user
		* belongs_to: post
4. course
	* id
	* coursename
	* models:
		* has_many: usercourse
5. usercourse
        * id
	* user_id
	* course_id
	* starttime
	* endtime
	* models:
		* belongs_to: user
		* belongs_to: course
6. userrole
        * id
	* user_id
	* rolecode
	* models:
		* belongs_to: user

7. uploader(for posts)
        * TBA

8. points
        * TBA(tran_history and balance table required...)