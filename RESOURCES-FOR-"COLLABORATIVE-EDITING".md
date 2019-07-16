## BLOG POSTS
###  EXISTING SOLUTIONS

1. **"Open source collaborative text editors"**

- **AUTHOR**: Jure Triglav 
- **DATE**: May 2019
- **LINK**: https://juretriglav.si/open-source-collaborative-text-editors/
- **SUMMARY**: A quest for the best open-source rich text editor, a "plug-and-play editor usable in a product". Two products answer this problem: CKEditor5 and Atlaskit Editor.
- **CONCLUSION**: It exists two good products to plug and play in order to build a product based on collaborative edition.

2. **"Open Source Collaborative Editors"**
- **AUTHOR**: Pierre Hedkvist
- **DATE**: Feb 2019
- **LINK**: https://www.pierrehedkvist.com/posts/4-open-source-collaborative-editors
- **SUMMARY**: A test of different solutions that exist in the field. 
    - **Firepad** that saves any backend necessity since you just have to past it. Three different front-end editors: CodeMirror, Monaco, and Ace.js.
    - **ShareDB**: real-time sync for JSON based docs; use OT algorithm; use Quill as front-end editor; good for embedding images (base64?)
    - **Yjs**: CRDT; offline-first P2P; supports Ace, CodeMirror, Monaco; communication protocols: WebRTC, WebSockets, and XMPP.
    - **CKEditor5**: great interface; GPL2+ license. 
- **CONCLUSION**: A simple plug&play solution, Firepad, exists and is the best for those who don't want to put hands in the backend.

### FEEDBACK
1. **"Lessons learned from creating a rich-text editor with real-time collaboration"**
- **AUTHOR**: Szymon Cofalik
- **DATE**: Oct 2018
- **LINK**: [https://ckeditor.com/blog/Lessons-learned-from-creating-a-rich-text-editor-with-real-time-collaboration/](https://ckeditor.com/blog/Lessons-learned-from-creating-a-rich-text-editor-with-real-time-collaboration/)
- **SUMMARY**: 
    - changing the approach and **making collaborative a core feature**, so rewriting entirely the product they have (CKEditor4)
    - **4 years** to succeed
    - "Real real-time collaboration" : not really supported by products that boast to support it.
    - Some **shortcuits and pitfalls**: content locking; "read-only" mode; manula conflict resolution; poor conflict resolution; basic features.
    - **Core problem**: resolve ***conflicts*** to ensure ***consistency***. Not possible to act as if conflicts will be unfrequent and so skip them!
    - **Approaches to resolve conflicts**: **OT** and **CRDT**. They chose OT.
    - But **basic OT** (insert, delete, change attributes) is not enough for a powerful WYSIWYG HTML editor and not a plain text editor: linear data model does not fit the tree-based HTML language.
    - **Development of an OT for tree data structure** -> 1 year at least and modifications during 2 years.
    - **Enhancement over the basic three operations** : rename; split, merge, wrap, unwrap; marker. Goal: get some good semantics( split vs insert+move)
    - **Further Extensions**:  graveyard root; ranges of nodes; operation breaking; selective undo mechanisms.
    - **Dedicated collabortion features**: comment features; User's selection; presence list 
- **CONCLUSION** : 
    - They built a product with a ton of features, not just text and images with no tradeoffs regarding the user experience.
    - Very long effort (42 man-years) with many developpers to succeed (25+)
    - Build from scratch OT.
    - Very powerful solution
    - Our project does not have to cover all the features of an editor since editing is not the core problem; core problem is writing in a collaborative way. CKEditor could be considered as a too powerful solution. We can assume tradeoffs in the user experience with editing features. 

## WYSIWYG EDITORS

* List: https://github.com/JefMari/awesome-wysiwyg