# Property Rules Troubleshooting

Use **Try it** in the rule editor to separate a condition problem from an issue in the content workspace.

| Symptom | What to check |
| --- | --- |
| A property does not change when an input changes | Confirm the rule is enabled, the condition uses the intended property and comparison, and the target has the expected matching and otherwise behavior. Test both cases with **Try it**. |
| A conditional required property prevents publishing | Review the matching branch and enter a value when the condition is true. Conditional requirements are checked on the server when publishing. |
| A hidden property's previous value appears missing | Hiding a property does not clear its value. Change the condition to show the property again. |
| A rule does not affect a block inside Rich Text Editor | Inline-edited RTE blocks do not have a block workspace context. Open that block in its own editor; publish validation still checks conditional requirements. |
| You need to find invalid rules across types | Open **Settings → Property Rules** to review reported problems. |

## Related

- [Writing Rules](writing-rules.md)
- [Publish Validation](publish-validation.md)
- [FAQ](faq.md)
