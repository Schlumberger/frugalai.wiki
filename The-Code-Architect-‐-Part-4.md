# The Code Architect - Part 4 - Creating Agents that Receive Upstream Input

When we created the System Prompt for the `RequirementsAgent` it was the root of the DAG and so the only input was the user's prompt. Now that we are going deeper into the computation graph will have the output from upstream agents as well. 

Often the intermediate outputs are not intended for the subject matter expert; so we can be more concise and use structured formats such as `JSON` to encourage compact outputs that have roughly the same token-count each time (meeting our **frugal** requirement).

The next prompt in our [routing](https://github.com/Schlumberger/frugalai/wiki/Agents-and-Routing) is a `DomainModelAgent` but this is, of course, just a generated suggestion from an LLM. Our goal is to use [standard architectural patterns](https://en.wikipedia.org/wiki/Design_Patterns) so we will instead find out whether a `PatternSelectionAgent` can do this directly from the output for our `RequirementsAgent`.

In the `automation\agents` directory see whether your initial DAG created a `PatternSelectionAgent`, if not you can create one by copying and renaming one of the existing `*_agent.json` `*_prompt.txt` pairs.

From `localhost:5000` open the Prompt Creator.

This time the prompt should contain both the instructions and the example input (which you can copy from the previous [test of the RequirementsAgent](https://github.com/Schlumberger/frugalai/wiki/The-Code-Architect-%E2%80%90-Part-3)).

```
As the PatternSelection agent in a system that is A workflow that uses Gang-of-Four software patterns to create an object-oriented python code,
this agent Selects the most appropriate Gang-of-Four design patterns for the identified requirements.

The input to this agent comes from an upstream RequirementsAgent and is like:
...
```
where you add the example output from the previous test to replace the `...`

**Tip** Use a text editor when preparing these longer prompts, so you can both store them (so you can try them multiple times or create variations on them) and can cut-and-paste them into the **Thrifty** interface.

Paste the proposed system prompt into the file `automation\agents\PatternSelection_prompt.txt` and add this as a downstream agent by updating the `routes_testing.yaml`:

```  - path: /testing
    methods: [GET, POST]
    agent_dir: ./automation
    workflow:
       RequirementsAgent : []
       PatternSelectionAgent : [RequirementsAgent]
    visitor: DefaultVisitor
```

Then restart **Thrifty** to pick up the changes to the `routes_testing.yaml` and run the [test workflow again](https://github.com/Schlumberger/frugalai/wiki/The-Code-Architect-%E2%80%90-Part-3).

This time the `RequirementsAgent` will run and pass the requirements to the `PatternSelectionAgent`.

The output from the `PatternSelectionAgent` is currently in 3 sections and tabular
```
Section 1: Pattern Mapping Table

| Requirement/Workflow Name            | Selected GoF Pattern(s)                 | Pattern Intent                                                         | Justification                                                                                                                        |
|--------------------------------------|-----------------------------------------|------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| User Registration & Authentication   | **Factory Method, Proxy**               | Factory Method: Define interface for creating objects in subclass; Proxy: Control access to object | Factory Method: For extensible user creation logic (future user types, e.g., admin); Proxy: To control access to protected resources (authenticated features) as per FR-011, NFR-001. |
| Profile Management                   | **Builder, Memento**                    | Builder: Construct complex objects step by step; Memento: Capture and restore object state      | Builder: For assembling/modifying complex profiles (FR-002, AC-001); Memento: Enable undo/rollback of profile edits, if needed.                                        |
| User Search                          | **Iterator, Strategy**                  | Iterator: Sequential access to elements; Strategy: Encapsulate interchangeable algorithms       | Iterator: To traverse/search user lists (FR-003, AC-002); Strategy: For pluggable search/filter algorithms (e.g., by name, title, location).                              |
| Connection Management                | **Observer, Command**                   | Observer: Notify dependent objects of changes; Command: Encapsulate requests as objects         | Observer: Notify users of connection requests/updates (FR-004, FR-005, FR-006, AC-003); Command: For encapsulating accept/decline actions (undo/redo potential).           |
| Direct Messaging                     | **Mediator**                            | Mediator: Define object that encapsulates how objects interact                                  | Mediator: Centralizes message exchange logic between users, decoupling User and Message entities (FR-007, AC-004).                                                        |
| Feed Posting & Interaction           | **Observer, Composite**                 | Observer: Notify dependents of posts/updates; Composite: Compose objects into tree structures   | Observer: Notify followers/connections of new posts/comments/likes (FR-008, FR-009, AC-005); Composite: For nested posts/comments structure.                              |
| Post/Comment Deletion                | **Command**                             | Command: Encapsulate requests as objects                                                       | Command: Encapsulates delete operations, supports undo/redo actions (FR-010, AC-001, AC-005).                                       |
| Account Administration               | **Proxy, Command**                      | Proxy: Control admin access; Command: Encapsulate admin actions                                | Proxy: Restrict administrative actions to admins (FR-012, AC-007); Command: Encapsulate admin management tasks (e.g., suspend/delete user).                                |

---

Section 2: Pattern Coverage Summary

- **Factory Method:** User Registration & Authentication
- **Proxy:** User Registration & Authentication, Account Administration
- **Builder:** Profile Management
- **Memento:** Profile Management
- **Iterator:** User Search
- **Strategy:** User Search
- **Observer:** Connection Management, Feed Posting & Interaction
- **Command:** Connection Management, Post/Comment Deletion, Account Administration
- **Mediator:** Direct Messaging
- **Composite:** Feed Posting & Interaction

---

Section 3: Pattern Selection Notes

- Profile Management: Memento is included in anticipation of undo/redo or rollback needs, though not explicitly required.
- User Search: Strategy is selected for extensibility if search/filter methods diversify; current requirements only imply basic search.
- Observer for Feed/Connections: Assumes real-time or event-driven notifications are required; if not, pattern may be reconsidered.
- Command is applied where user/admin actions may need to be tracked, undone, or queued, though explicit undo/redo is not in requirements.
- Proxy is selected for access control based on authentication/authorization needs, but may be refined with more detailed security requirements.
- Composite for posts/comments assumes a hierarchical/nested comment structure; if only flat comments are allowed, this may not be necessary.
- No patterns are selected for non-existent workflows such as multimedia, profiles verification, groups/events, analytics, or premium features due to requirement gaps.
- Selection is provisional where requirements are ambiguous or extensibility is anticipated (see Section 6: Open Questions).
```

But here we only really need to know which patterns are chosen and which requirements are met by that choice.
