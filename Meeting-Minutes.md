# Nov 27

* Aufgabenbeschreibung 

# Nov 21

* If TomP2P is bootstrapped, how does it react to further bootstrapping calls?
  * What if a later bootstrap fails?
  * What if a later bootstrap connects to a peer outside of the first bootstrapped network?
  * => Bootstrapping in a later stage is supported. Should be done continously!
* Multiple interfaces
  * peer.peerAddress just finds a random one (seems to be the first in ifconfig)
  * how can we find the outermost peer address?
  * is it possible by just using the peer id?
  * We found https://github.com/tomp2p/TomP2P/blob/4d14c79462ca919a1ac50f75de3321d4590c918e/examples/src/main/java/net/tomp2p/examples/ExampleDiscover.java#L83
    * Why do we have to specify ipAddress and port? That's exactly what we want to find out
  * Should we use discoverInterfaces and just use the first public one?
  * Should we put all interfaces from discoverInterfaces in the DHT and on the sending side, try all of them out until one is ok?
  * => It's recommended to discover your peer address from a well-known peer

# Nov 14

We skipped this meeting since there were only updates and no questions

# Nov 7

* What citation style should we use? Is [123] ok?
  * Yes
* How should we cite Thomas?
  * Just be consistent
* TURN P2P doesn't seem feasible
  * Other approaches, see issues
  * https://github.com/dwrtc/sa/issues/37
  * https://github.com/dwrtc/sa/issues/38
  * https://github.com/dwrtc/sa/issues/39

# Nov 6 - Meeting with AnneMarie O'Neill

(AnneMarie is an English lecturer at HSR Rapperswil)

We approached AnneMarie with the topic of proofreading our study thesis. To see what our intended writing style is and what parts need improval, we sent AnneMarie the current state of our thesis.

She proofread this version until our meeting and suggested some improvements:

* Use a consistent tense
* Do not use contractions in academic writing
* Make sure citations are correct
* Check quote marks (start marks seem to be the wrong way around)

# October 31

* What do you think about the code?
  * Looks good!
* How can we avoid https://github.com/dwrtc/dwrtc/issues/54
  * TomP2P marks a peer as "non-reliable" when it detects issues with it. But this only applies to DHT operations. So, direct messages shouldn't be affected. 
* Do we really need https://github.com/dwrtc/dwrtc/issues/52
  * (Thomas replied to the issue directly)
* What about https://github.com/dwrtc/dwrtc/issues/59
  * non-issue to us, so we're leaving it at the moment

# October 24

* Started writing
* Some refacorings

Ask:
* Bachelor theses?
  * Thomas has some ideas
* Code? 
  * Yes, please send
* How should we do the shutdown? Current idea is best-effort with destructor/finalizer
  * Best-effort should be ok

# October 17

* Basic stuff seems done
* Maybe a demo? But maybe we hit the demo effect, as usual (we also have a video for fallback)

Ask:
* We still have 10 weeks left (including this week). If we have a solution for deployment, is this all that needs to be done in this thesis?
  * 3 weeks writing
  * 3 weeks deployments
  * 4 weeks polishing and more QA
  * seems quite pessimistic...
    * ==> Thomas sees some engineering tasks left
    * Deployment
    * Can we use TURN servers that are decentralized too (in a similar fashion)?
    * Can we make TURN more robust, e.g. when one goes down it automatically switches to another one? (otherwise, the call drops).
    * After that, we'll see if there's more time left to do, but otherwise this is about the size expected.
* Could we put our bootstrap servers under dsl.hsr.ch
  * Would be ok for Thomas, but we'd have administrative/technical challenges. We'll start doing this on our own and maybe move it later.
* Can we check if TomP2P is bootstrapped?
  * When the future is awaited, it should display a status. Maybe related to https://github.com/dwrtc/dwrtc/issues/27 

# October 10

Objective:
* Signaling for WebRTC works until next week

Ask:
* `objectDataReply`/sendDirect: multiple listeners?
  * multiple listeners are not supported, you have to write your own dispatcher
* Automatic ports choosing?
  * `ports(0)` should let TomP2P choose its own peer
* Docker?
  * TomP2P includes a mechanism that finds outer addresses. However, it may not work between multiple levels of NAT.
* AwaitListener / Await?
  * We shouldn't use those, but use addListener
* Ideas for next steps?
  * Polish GUI so we can have an example app
  * Example app should also work over the Internet

# October 3

Present:
* Proof of Concept

Ask:
* SA mündliche Prüfung
  * Thomas will take it out
* sendDirect
  * found an example by other students
* new API examples? API examples in general/"how to do X in TomP2P" 
  * use [these](https://github.com/tomp2p/TomP2P/tree/tomp2p-parent-5.0-Beta8/examples/src/main/java/net/tomp2p/examples)
* Brainstorming additional features 
  * we and Thomas will think about it

For next week:
* Tell if we're on track for having a proper solution in 2 weeks from now

# September 26

Present:
* Project idea
  * Sounds reasonable

Open questions:
* Has the front page to be exactly as in the template?
* What's the specific project description (do we include an evaluation)?
  * We'll get it later
* How granular do we have to track time? Is hours/category (~5) ok?
  * Do what you want
* Use Kotlin instead of Java?
  * Ok
* Is it OK to do the thesis in English?
  * Ok

For next week:
* Write some of the project management stuff
* Design the architecture
* Write a really basic POC

# September 20

* We checked codecs and such, and we found out that we wouldn't like implementing a (Java) GUI and send/receive media streams etc.
* We'd rather use WebRTC for that, but implement the signalling plane ourselves
* We came to the conclusion, that we could split this up. Priority 1: implement signalling plane (prepare both clients for an upcoming connection, exchange connection details, etc). Priority 2: maybe start the actual connection over this network
  * There are some drawings to understand this idea further, but they're not yet ready

# September 19

* Kickoff
* Discussed the scope of the project => should use TomP2P
* "P2P Skype" is still an option and we're gonna have a look at that first
* Until next week:
  * Check if OPUS and/or AV1 are candidates for a P2P Skype
    * We didn't define if just audio or also video
    * Issue is probably performance
    * We defined a laptop as a minimal platform, but not powerful machines
  * Set up project
  * Check distribution method: [Flatpak](https://flatpak.org/), [AppImage](https://appimage.org/)

