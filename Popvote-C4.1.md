The Collective Code Construction Contract (C4) is an evolution of the github.com [Fork # Pull Model](http://help.github.com/send-pull-requests/) , aimed at providing an optimal collaboration model for free software projects. This is a Popvote specific version of [revision 1 of the C4 specification](http://rfc.zeromq.org/spec:22).

* Name: Popvote C4.1
* Editor: Gareth Hayes <gareth.hayes@gmail.com>
* State: stable

## License

This Specification is free software; you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation; either version 3 of the License, or (at your option) any later version.

This Specification is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with this program; if not, see <http://www.gnu.org/licenses>.

## Language

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119](http://tools.ietf.org/html/rfc2119).

## Goals

The Popvote C4 is intended to provide an optimal collaboration model for the Popvote project. It has these specific goals:

* To maximise the scale of the community around the Popvote project by reducing friction for new Contributors, and creating a scaled participation model with strong positive feedbacks;

* To relieve dependencies on key individuals by separating different skill sets so that there is a larger pool of competence in any required domain;

* To allow the project to develop faster and more accurately, by increasing the diversity of the decision making process;

* To support the natural life cycle of Popvote versions from experimental through to stable, by allowing safe experimentation, rapid failure, and isolation of stable code;

* To reduce the internal complexity of the Popvote repository, thus making it easier for Contributors to participate while reducing the scope for error;

* To enforce collective ownership of the Popvote project and reduce the risk of hijack by hostile entities.

## Design

### Preliminaries

* Popvote SHALL use the git distributed revision control system.

* Popvote SHALL be hosted on github.com, herein called the "Platform".

* Popvote SHALL use the Platform issue tracker.

* Popvote SHOULD have clearly documented guidelines for code style.

* A "Contributor" is a person who wishes to provide a patch, being a set of commits that solve a clearly identified problem in the simplest manner possible.

* A "Maintainer" is a person who merges patches to the project. Maintainers are not developers; their job is to enforce process.

* Contributors SHALL NOT have commit access to the repository unless they are also Maintainers.

* Maintainers SHALL have commit access to the repository.

* Everyone, without distinction or discrimination, SHALL have an equal right to become a Contributor under the terms of this contract.

### Licensing and Ownership

* All Popvote code and content SHALL use the AGPLv3 license.

* All contributions to the project source code ("patches") SHALL use the same license as Popvote.

* All patches are owned by their authors. There SHALL NOT be any copyright assignment process.

* The copyrights in the project SHALL be owned collectively by all its Contributors.

* Each Contributor SHALL be responsible for identifying themselves in the project Contributor list.

### Patch Requirements

* Maintainers and Contributors MUST have a Platform account and SHOULD use their real names or a well-known alias.

* A patch SHOULD be a minimal and accurate answer to exactly one identified and agreed problem.

* A patch MUST adhere to the Popvote coding style guidelines.

* A patch MUST adhere to the "Evolution of Public Contracts" guidelines defined below.

* A patch SHALL NOT include non-trivial code from other projects unless the Contributor is the original author of that code.

* A patch MUST build cleanly and not produce errors.

* A patch commit message SHOULD consist of a single short (less than 50 character) line summarising the change, optionally followed by a blank line and then a more thorough description.

* A "Correct Patch" is one that satisfies the above requirements.

### Development Process

* Change on the project SHALL be governed by the pattern of accurately identifying problems and applying minimal, accurate solutions to these problems one patch at a time.

* To request changes, a user SHOULD log an issue on the project Platform issue tracker.

* The user or Contributor SHOULD write the issue by describing the problem they face or observe.

* The user or Contributor SHOULD seek consensus on the accuracy of their observation, and the value of solving the problem.

* Users SHALL NOT log feature requests, ideas, suggestions, or any solutions to problems that are not explicitly documented and demonstrable.

* Thus, the release history of the project SHALL be a list of meaningful issues logged and solved.

* To work on an issue, a Contributor SHALL fork the project repository and then work on their forked repository.

* To submit a patch, a Contributor SHALL create a Platform pull request back to the project.

* A Contributor SHALL NOT commit changes directly to the project.

* A Contributor MAY directly send a pull request containing a problem and solution statement without logging a separate issue.

* To discuss a patch, people MAY comment on the Platform pull request, on the commit, or elsewhere.

* To accept or reject a patch, a Maintainer SHALL use the Platform interface.

* Maintainers SHOULD NOT merge their own patches except in exceptional cases, such as non-responsiveness from other Maintainers for an extended period (more than 1-2 days).

* Maintainers SHALL NOT make value judgments on correct patches (all correct patches SHALL be merged).

* Maintainers SHALL merge correct patches from other Contributors rapidly.

* The Contributor MAY tag an issue as "Ready" after making a pull request for the issue.

* The user who created an issue SHOULD close the issue after checking the patch is successful.

* Maintainers SHOULD ask for improvements to incorrect patches and SHOULD reject incorrect patches if the Contributor does not respond constructively.

* Any Contributor who has value judgments on a correct patch SHOULD express these via their own patches.

* Maintainers MAY commit changes to non-source documentation directly to this Wiki or the Platform.

### Creating Stable Releases

* Popvote SHALL have one branch ("master") that always holds the latest in-progress version and SHOULD always build.

* Popvote SHALL NOT use topic branches for any reason. Personal forks MAY use topic branches.

* To make an alternative Popvote system or a stable release, someone SHALL fork the repository by copying it and thus become maintainer of the new repository.

* Forking a project for stabilisation or to create a competing system MAY be done unilaterally and without agreement of project maintainers.

* A stabilisation or alternative project SHOULD be maintained by the same process as the main project.


### Evolution of Public Contracts

* All Public Contracts (APIs or protocols) SHOULD be documented.

* All Public Contracts SHOULD have space for extensibility and experimentation.

* A patch that modifies a stable Public Contract SHOULD not break existing applications unless there is overriding consensus on the value of doing this.

* A patch that introduces new features to a Public Contract SHOULD do so using new names.

* Old names SHOULD be deprecated in a systematic fashion by marking new names as "experimental" until they are stable, then marking the old names as "deprecated".

* When sufficient time has passed, old deprecated names SHOULD be marked "legacy" and eventually removed.

* Old names SHALL NOT be reused by new features.

* When old names are removed, their implementations MUST provoke an exception (assertion) if used by applications.

### Project Administration

* The Popvote founders SHALL act as Administrators of Popvote.

* Administrators SHALL have access to the Popvote domain name and server.

* Administrators SHALL build new patches on the dev server and SHOULD wait 24 hours before deploying to the production server.

* The Administrators SHALL ensure their own succession over time by promoting the most effective Maintainers.

* A new Contributor who makes a correct patch SHALL be invited to become a Maintainer.

* Administrators MAY remove Maintainers who are inactive for an extended period of time, or who repeatedly fail to apply this process accurately.

* Administrators SHOULD block or ban "bad actors" who cause stress and pain to others in Popvote. This should be done after public discussion, with a chance for all parties to speak. A bad actor is someone who repeatedly ignores the rules and culture of Popvote, who is needlessly argumentative or hostile, or who is offensive, and who is unable to self-correct their behaviour when asked to do so by others.

## Further Reading

* [Argyris' Models 1 and 2](http://en.wikipedia.org/wiki/Chris_Argyris) - the goals of C4.1 are consistent with Argyris' Model 2.

* [Toyota Kata](http://en.wikipedia.org/wiki/Toyota_Kata) - covering the Improvement Kata (fixing problems one at a time) and the Coaching Kata (helping others to learn the Improvement Kata).

## Implementations

* The [ZeroMQ community](http://zeromq.org)  uses the C4.1 process for many projects.
* [OSSEC](http://www.ossec.net/)  [uses the C4.1 process](http://ossec-docs.readthedocs.org/en/latest/oRFC/orfc-1.html).
* The [Machinekit](http://www.machinekit.io/) community [uses the C4.1 process](http://www.machinekit.io/about/).