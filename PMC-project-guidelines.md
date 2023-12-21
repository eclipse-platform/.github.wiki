This page is used to document project standards and guidelines.

# Issues

With the move to Github the usage of issues and pull requests became
relatively similar.
PR and issues can both be commented on, referred to and linked to.

Hence the PMC decided that you do not need to create an issue for
functional changes in case you can directly publish the code change as
PR. Issues are still valuable for users to report issues or for
changes which you plan to do in the future or at multiple steps etc. PR should be preferred in
case you can, so that the discussion involves both the code change and
the design.


We hope that this will reduce the noise the project members
receive and remove additional steps in the process which do not add
value. Most of the documentation of a final change should be in the
commit message and the surrounding discussion can be captured either
in the issue or the pull request.

Subprojects are free to require a separate issue for each PR if they agree that that is the best workflow for their area. 

# Commit messages

Each commit should be well documented via the commit message, the commit body should give an explanation why you are
doing this change. 

It is not sufficient to describe that in the PR or
issue, it should be part of the commit message.


To be filled with guidelines regarding the UI updates removal of unmaintained functionality and other topics.

# Committer disagreement resolution

In the case committers disagree on a code change or another change they should:

* Ask a Project Lead(s) for resolution on the topic.
* Project Lead(s) should clearly state their resolution is **as Project Lead** to eliminate chances that people are not aware of hierarchy.
* In case of disagreement with a Project Lead issue, the issue can be brought to the Eclipse PMC for decision by the disagreeing party.
* The Eclipse PMC decision may be overridden via a project-wide vote on the issue.
* A disagreement with the PMC may be escalated to the EMO and beyond as described in the Eclipse Foundation Project Handbook's [grievances section](https://www.eclipse.org/projects/handbook/#6_5_Grievance_Handling).
* At any point a committer may decide to ask for majority vote on an issue. It **MUST BE** held on the project development list and must be clearly marked as such e.g. by prefixing mail subject with [VOTE]. This will only be valid if a majority supports one of the proposed solutions.

Committing changes in case of pending concerns from committers without the above process should not happen. Also you should not revert changes without following the above guidelines. 

# API removal process

See [Eclipse Project Deprecation Policy](https://wiki.eclipse.org/Eclipse/API_Central/Deprecation_Policy) for more information.

For new API planned removals use:

* For Java code use the @Deprecated annotation (see below for an example) and optional additional Javadoc. This can only be applied for bundles using a minimum BREE of Java 11. An extra entry in the removal document from [removal document](https://github.com/eclipse-platform/eclipse.platform.common/blob/master/bundles/org.eclipse.platform.doc.isv/porting/removals.html) is not necessary anymore
* Keep the [removal document](https://github.com/eclipse-platform/eclipse.platform.common/blob/master/bundles/org.eclipse.platform.doc.isv/porting/removals.html) for cases in which the bundle is below Java 11 or for other special which do not fit into the Java code. For such cases a new entry is necessary for planned API removals
* If appropriate the @noextend @noreference and @noinstantiate Javadoc annotation should be added to code

PMC approval for planned API removal is required, either via the pull request or via the mailing list
After 2 years of announced deletion, the API can be removed
Javadoc generates a detailed [list of forRemoval](http://help.eclipse.org/latest/topic/org.eclipse.platform.doc.isv/reference/api/deprecated-list.html#forRemoval) API which is also link to in the [removal document](https://github.com/eclipse-platform/eclipse.platform.common/blob/master/bundles/org.eclipse.platform.doc.isv/porting/removals.html)

Example of a deprecation comment:

``` 
* XXX
 * @noreference
 * @noextend
 * @noimplement
 * @deprecated This XXX (class/method/field) will be removed in a future release. Use XXX instead.
 */
@Deprecated(forRemoval = true, since = "4.16")
``` 
* The PMC may decide to back out of an API removal
* In general, removing a deprecated API does NOT cause the increase of the major version segment.



# UI Guidelines:

Eclipse UI (current colors, layout) is not API and Eclipse should follow OS guidelines.


## Operating System UI Guidelines

Gnome UI guidence https://developer.gnome.org/hig/patterns/feedback/dialogs.html

Mac UI guidence https://developer.apple.com/design/human-interface-guidelines/components/presentation/alerts/

Windows UI guidence https://docs.microsoft.com/en-us/windows/apps/design/controls/dialogs-and-flyouts/dialogs
