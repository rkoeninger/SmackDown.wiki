

/*
optional play minion, optional play action pushed onto stack0
"beginning of turn"
cards like sprout, mushroom kingdom push abilities onto stack1
if stack1 abilities cause an effect, the new effects are pushed onto stack2
(generally: the result of stackN abilityies push abilityies onto stackN+1)
repeat until ability stack is empty or
	there are no more required abilities/effects and user ends turn
if any bases are capped:
	user selects a base to break (if more than 1 is currently capped)
	/// need a special ability stack for each player
	/// something like Hidden Ninja :: Chronomage would push a Special { Play an Action }
	/// onto the special ability stack for that player
	get new base from top of base deck
	"before base scores"
	score the base
	"after base scores"
	move all remaining minions to their owner's discard piles
	replace base with the new base (and everything on it that has moved there)
	check if any more bases have capped
"end of turn"
draw two cards
while hand size > 10
	required discard 1
*/

!!!!!!!!!! we need to be sure - is a minion on the base when its ability runs???????????
after a base scores, minions and actions are removed from it, then the "after score"
	abilities run

selection modes {
	select item from Set
	select subset of Set
	set item ordering
	set number in range
}

locations {
	base {
		inBaseDrawPile
		inBaseDiscardPile
		onTable
	}

	minion {
		inOwnerDrawPile
		inOwnerDiscardPile
		inOwnerHand
		onBase(base)
	}

	action {
		inOwnerDrawPile
		inOwnerDiscardPile
		inOwnerHand
		onBase(base)
		onMinion(minion)
	}
}

scopes {
	thisCard
	forMinion
	forBase
	forPlayer
	forTable
}

events {
	minion played
	minion moved
	minion bounced
	minion destroyed
	minion retired - moved to discard when a base caps
	action played
	action destroyed
	card drawn
	card discarded from hand
	card move to hand from discard
	player points changed
	base capped

	base {
		turn beginning
		when scoring
		when minion played here
	}

	minion {
		when played
		before score
		after score
		when destroyed
		when moved
		when bounced
		when retired
	}

	action {
		when played
		before score
		after score
		when destroyed
	}
}

abilities {
	play minion {
		select minion (can be pre-selected/provided)
		select base
	}
	play action {
		select action (can be pre-selected/provided)
		select base/minion/table
	}
	move minion {
		select minion
		select destination
	}
	bounce minion {
		select minion
	}

}

They're coming to get you - ony out, you may play a minion here from your discard (instead of from hand)
	only zero or one minion per turn
Overrun - other players cannot play minions on this base, destroy at the start of your next turn
School of Wizardry - after this base scores, the winner may look at the top 3 cards of the base deck
	and choose the one to replace this base, put the others back in any order
	(if there's a mutli-way tie?????)
Flametrap, Leprechaun - "its ability is resolved first" how to do that
Block the Path - play on a base, select a faction, minions of that faction cannot be played here
Mark of Sleep - choose a player, that player cannot play actions on their next turn
Hideout - play on a base, if another player's action would affect your minions here, destory this card
	and the action does not affect your minions
Escape Hatch - play on a base. when your minions here are destoryed,
	place them into your hand instead of the discard pile
Ornate Dome - play on a base. destroy all other player's actions here.
	other players may not play actions here
Aggromotive - if you have a minion here, you have +5 power here
Steam Queen - your actions are not affected by other player's action
Mechanic - choose an action from discard pile
	that can be played as a action and play it as an extra action
Microbot Reclaimer - if this is the first minion you played this turn...
Infiltrate - play on a base, destroy an action that has been played here,
	ongoing: you may ignore this base's ability until the start of your next turn
	???????put this action in discard at the start of next turn?
Smoke Bomb - play on one of your minions, ongoing: this minion is not affected
	by other player's actions. destroy this card at the start of your next turn
Ninja Acolyte - special: on your turn, if you have not yet played a minion,
	you may return this minion to your hand and play an extra minion on this base
Water Lily - ... only use one Water Lily's ability per turn
Entangled - Play on a base, Ongoing: minions may not be moved or returned to hands
	from any base where you have a minion. Destroy this card at the start of your turn.
Make Contact - you can only play this card if it is the last card in your hand
	play on a minion. treat this minion as yours while it and this card are in play
Incorporeal - play on one of your minions ongoing: this minion is not affected
	by other player's cards
Specter - special: if you have 2 or fewer cards in your hand, any time you can
	play a minion, you can play this card from your discard pile instead
Dread Gazebo - players may not play actions on this base
Tooth and claw and guns - play on a minion. ongoing: if an ability would affect
	this minion, destory this card and the ability does not affect this minion
Wildlife Preserve - play on a base. ongoing: your minions here are not affected
	by other player's actions
Tsars Palace - minions of power 2 or less cannot be played here
Jammed Signal - play on a base, all players ignore this base's abillity


Could you use Hidden Ninja (Special: Before a base scores, play a minion there) to play a Chronomage (You may play an extra action this turn) to give yourself the ability to play an action in the scoring phase of a turn? The scoring phase is in fact part of a turn according to the rules.
	Yes, but it would have to be done immediately. What if it's another players turn? Could you wait and play it as a special after some other player's have used their specials?

If a minion is moved, attached actions stay attached.
If a minion is returned to hand, attached actions are discarded.
Nothing can be attached to a card in the draw pile or discard pile (or the base draw or discard) or in a player's hand.
Minions that are not destructable - they don't send out the "minion destroyed" event when targeted and Brownie/Gremlin would not cause the attacking player to discard. Would a defensive card like "tooth and claw" be tripped? Having General Ivan in play and sprouts on Field of Honor/Cave of Shinies does not score points.

If I have three Scouts on Evans City Cemetery, and have the highest amount of power there when the base scores, what happens? Do the Scouts return to my hand before I discard, or after I draw five new cards?
	Either order, it's up to the player


! maybe we need to reverse the concept of the gameflow
  instead of selecting a move like "play minion", then selecting a minion
  the player has the cards in their hand(/discard) that are playable
  and they pick one





class Stack {
  var frames = List[StackFrame]()
  
  /** If another effect with the same cause is in the stack,
      insert into the same frame. If not, insert into a new
      frame on top. */
  def insert(effect: Effect)
  
  /** Insert into the same frame as the coinciding effect,
      or insert into a new frame on top. */
  def insert(effect: Effect, coincidence: Effect)
  
  /** Inserts into the bottom frame or creates a new frame
      if stack is empty. */
  def insertBottom(effect: Effect)
}

class StackFrame(val cause: Cause) {
  var effects = Set[Effect]()
}

trait Cause

trait Effect extends Cause {
  def cause: Cause
}

class Minion extends Cause

class Action extends Cause

class Base extends Cause

class Table extends Cause
