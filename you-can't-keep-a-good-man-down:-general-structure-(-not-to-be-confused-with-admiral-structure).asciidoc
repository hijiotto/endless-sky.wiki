other ideas: shitposty "friend of the throne" mission series with occassional subsequent upsides

new feature: on the info page or perhaps in the logbook, a place for all of the titles various factions/people/planets/etc have given you. ex: Seeker (Remnant), Friend of the Drone (self-declared), Hero of Deneb (Free Worlds/Republic), etc.


Req: pirate swizzle or + pirate rep, 

buccaneer bay (BB)


I through V Intro to Iain Asir (Name:_____________)
VI onwards travails (Name: You Can't Keep a Good Man Down)
Missions II and V meant to be losses/writeoffs
All should be shambolic


I. supposedly selling pirated proprietary software keys that in reality just contains rebadged freeware.  
	A. deep tech wanted by syndicate --> take Iain to Deep to "meet a guy" for real thing at significant (stolen) discount
	B. guy doesn't show up --> go to freedom to get a fake
		1. you have to option to leave iain here.  you only get paid if you go through witht the fakes though
		Iain is squatting with his head in his hands "the interest on this loan is killer—literally. i have no choice but to show up with the goods."
		Iain is a quick talker and seems an excellent negotiator, but the collective smells blood in the water and charges an eye-watering price for some rebadged freeware.
	C. <first> suggests hiring a few pirate ships to chase you / strafe meetup site to justify a quick handoff (remote world) where they don't check _that_ much of the shipment (maybe only 10 or so keys before they decide the situation is untenable and just pay you)
		1. the sale fails and you get no money if you don't hire the pirates
			Iain Asir is clearly considering it, undoubtedly concerned by the shrinking profit margin that hiring a pirate fleet would represent after already having been wrung by the coding collective.
	D. one jump away they've figured it out and it seems they've figured out the con—outrun syndicate ships back to BB
	E. Actually pretty lucrative.  if you suggested the pirate fleet Iain pays you extra "never let it be said i shafted anybody" well, you think, except for the odd Syndicate company.

II. transport exotic animals to pirate warlord who wants several dragons (and a few other creatures) from skymoot
	A.  iain contacts you about a deal.  you ask if it's going to be shambolic like last time.  he responds "don't worry my friend, this is eeeeassssy money"
	B. you travel with Iain to skymoot to pick them up
	C. on the way back, hell breaks out and you must make an emergency landing 
		1. your ship is being piloted like you don't have enough crew
		2. the dragons have gotten loose and are fighting your crew members
		3. the dragons escape when you are in the atmosphere near the spaceport
	D. Iain talks the spaceport authorities down from giving you a huge fine and jailtime.  Instead you have to pay a "mere" 100,000 credits.
	E. you take Iain back to BB where he'll "figure out" what to do with the animals (in the future Iain (even when he goes on the run) will have a rare lizard/reptile)


III. Hai outfits in BB (req: hai known, pre-hai reveal, possibly have any hai outfit installed on ship or heck post hai reveal also)
	A. iain calls them "them little squirrel guys up north"
	B. Return with hai missle launcher, rack, missiles
	C. Larger shipment (still not paid, promised for "later")
	D. Delay
	E. Escort pirate merchants to and back
	F. Escort final time
	G. Done: small payment --> wait a month or so later: Continuous income





IV. 



V. Counterfeit shambles









illegal <-1000000> [It appears that carrying machines that subvert the galactic economy has made you an enemy of the state.]

`	"Listen, it's one-hundo percent above board, no worries."`
choice
	`	"Cool, cool. No questions."`
		set "iainCreditSchmuck"
		goto "Agree"
	`	(You squint at him) "How exactly is a counterfeit credit machine 'above board'? Yes worries."`
`	Iain shifts in his seat.  "Okay, of course it isn't 'legal' in any system with a 'recognized government'", he says, using air-quotes, spilling his drink. The imperious bartender shoots him a withering look and Iain hastily wipes it up with his linen jacket.`
`	"But the point is this is a joint venture between a lot of people so all the key underworld figures have signed off on it."`
`	"The relevant ones," he hastily adds.`
choice
	`	"Alright, alright. I'm in."`
		goto "Agree"
	`	"And the irrelevant ones?"`
`	"They don't even know about it, most of them. Just a few, which is why we need to shift locations, but it's really no biggie."`
`	"I swear, it's a good thing: no drawbacks. It's just that sometimes other people want in on a good thing with no drawbacks"`
`	You consider the masses of pirates and "irrelevant" criminals who'd want to get their hands on a literal money tree and how much deterrance a single spaceship captain represents.`
choice
	`	"Yeah, fine. Whatever. I just hope this doesn't go south"`
		goto "ReluctantAgree"
	`	"Would not those 'other people' constitute 'drawbacks'?"`
`	"<first> I don't think those schmucks can hold a candle to you. You've been all over the galaxy. Forget all the details. It's just a simple run to <planet>.  Easy like a Sunday morning.  Are you in?"`
choice
	`	"I have a lot of misgiving about this, but," you pause.`
	`	"I'm sorry, Iain, this whole deal feels like there's more heat than I'd like. I'm going to have to say 'No.'"`
		goto "sayNo"
`	"But?" Iain asks hopefully.`
`	"But I am in. Cautiously. Reluctantly. This had better not go wrong."`
label "ReluctantAgree"
set "iainCreditReluctant"
`	Iain looks incredibly relieved.`
`	"Meet me at the spaceport in two hours."`
`	"I promise you—I swear one-hundred percent—this is going to be fantastic," he says.  "This might just truly be the making of us. It's worth it, I promise."
`	It almost sounds like he's trying to reassure himself.`
goto "loadCargo"
label "Agree"
`	Iain beams at you.`
`	"Meet me at the spaceport in two hours."`
`	"I promise you, this is going to be fantastic," he says.  "This might just truly be the making of us."
goto "loadCargo"
label "loadCargo"
`	Iain rushes out of the bar, knocking over a few stools as he goes.`
`	You spend a bit more time finishing your drink before eventually heading out—after being stuck with Iain's tab, of course.`
`	The <origin> spaceport is a place where clandestine deals and illegal cargo aren't taboo or abnormal.  Nonetheless, you proceed with an abundance of caution, waiting for a lull in activity before proceeding.`
`	The machines are quickly hurried to your ship and you immediately begin preparations to take off.`
`	As you finish strapping everything down, Iain sidles over.`
`	"Do everything you can to avoid getting scanned.  Things, uh, might get messy if you do.  Oh, and obviously, don't get caught."`
accept
label "sayNo"
set "iainCreditDeclined"
`	Iain looks crestfallen.`
`	"I guess I'll have to find someone else."`
decline









	account
		credits 480000
		score 400
		mortgage Mortgage
			principal 480000
			interest 0.004
			term 365