# Point-To-Point Working Group Wiki Pages
## Mailing List

A lot of discussion about the proposals in the point-to-point working group takes place on the working group mailing list: mpiwg-p2p (at) lists (dot) mpi-forum (dot) org. You can subscribe to this list [here](http://lists.mpi-forum.org/mailman/listinfo.cgi/mpiwg-p2p).

## Telecon Information

Fortnightly teleconferences are held, typically at 11am US Central time every other Monday. Please contact Dan Holmes (![email image](https://github.com/mpiwg-p2p/p2p-issues/wiki/email-address-image.gif)) to obtain connection details.

## Meeting Minutes

* **Telecon:** Monday, 31st July 2017 ([notes](https://github.com/mpiwg-p2p/p2p-issues/wiki/notes-2017-07-31))
* **Face-to-face:** Wednesday, 14th June 2017 ([notes](https://github.com/mpiwg-p2p/p2p-issues/wiki/notes-2017-06-14))
* **Telecon:** Monday, 27th March 2017 ([notes](https://github.com/mpiwg-p2p/p2p-issues/wiki/notes-2017-03-27))
* **Telecon:** Monday, 24th October 2016 ([notes](https://github.com/mpiwg-p2p/p2p-issues/wiki/notes-2016-10-24))
* **Telecon:** Monday, 1st February 2016 ([notes](https://github.com/mpiwg-p2p/p2p-issues/wiki/notes-2016-02-01))
* **Telecon:** Tuesday, 8th December 2015 ([notes](https://github.com/mpiwg-p2p/p2p-issues/wiki/notes-2015-12-08))
* **Telecon:** Monday, 23rd November 2015 ([notes](https://github.com/mpiwg-p2p/p2p-issues/wiki/notes-2015-11-23))

Old trac wiki minutes can be found [here](http://svn.mpi-forum.org/trac/mpi-forum-web/wiki/PtpWikiPage).

## Active Topics

Info query clarification:
[Issue #63](https://github.com/mpi-forum/mpi-issues/issues/63)
->
[PR #27](https://github.com/mpi-forum/mpi-standard/pull/27)

Allocating receive and freeing send:
[Issue #32](https://github.com/mpi-forum/mpi-issues/issues/32)
-> PR (none yet)

New built-in datatypes (FP16):
[Issue #65](https://github.com/mpi-forum/mpi-issues/issues/65)
&
[Issue #66](https://github.com/mpi-forum/mpi-issues/issues/66)
-> PR (none yet)

## Completed Topics

Deprecate point-to-point send cancel:
[Issue #26](https://github.com/mpi-forum/mpi-issues/issues/26)
->
[PR #26](https://github.com/mpi-forum/mpi-standard/pull/26)

Remove info key propagation during communicator duplication:
[Issue #52](https://github.com/mpi-forum/mpi-issues/issues/52)
->
[PR #14](https://github.com/mpi-forum/mpi-standard/pull/14)

Add new MPI_Comm_idup_with_info function:
[Issue #53](https://github.com/mpi-forum/mpi-issues/issues/53)
->
[PR #14](https://github.com/mpi-forum/mpi-standard/pull/14)

Allow application behaviour hints (assertions) in Info keys:
[Issue #11](https://github.com/mpi-forum/mpi-issues/issues/11)
->
[PR #14](https://github.com/mpi-forum/mpi-standard/pull/14)

### Cross-reference to old trac system tickets

    Issue #11: Assertions as communicator INFO keys
        Trac ticket 381: bucket for all proposed new INFO keys (good, bad and ugly)
        Trac ticket 461 no wildcards INFO key(s)
        Trac ticket 463 no point-to-point ordering INFO key(s)
        Trac ticket 470 no send/recv cancel INFO key(s)
        Trac ticket 487 no underflow INFO key
        Trac ticket 476 enabling the provision of assertions (rather than just hints) using INFO keys 

    Issue #26: Deprecate point-to-point send cancel
        Trac ticket 478 clarify wording of MPI_Cancel for send requests (rejected: moving forward with 479 and 480 instead)
        Trac ticket 479 deprecate MPI_Cancel for send requests (target errata for MPI 3.1)
        Trac ticket 480 remove MPI_Cancel for send requests (target MPI 4.0) 

    Issue #32: Allocating receive and freeing send
        Trac ticket 464 new Arecv and Fsend routines

## In-active Topics

    Streams (has been transferred to the Persistence WG)
    407 recv-reduce (retired, at proposer's request) 
