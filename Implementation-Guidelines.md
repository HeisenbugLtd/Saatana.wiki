# Data Sanitization

Data sanitization is an interesting issue. In a highly secure environment we'd like to guarantee that no traces of sensitive material are left lying around. The most useful approach would be based on [Rod Chapman's blog post](https://proteancode.com/2017/06/15/new-paper-sanitizing-sensitive-data-how-to-get-it-right-or-at-least-less-wrong/) ([PDF](http://proteancode.com/wp-content/uploads/2017/06/ae2017_final3_for_web.pdf))

Unfortunately, at the time of writing this, the approach has several issues:

* limited types (by-reference semantic/no copying)

    _Does not work_ with postconditions as 'Old cannot be used with limited types (using 'Old naturally implies copying).

* tagged types

    _Does not work_ when applied directly to the whole Context type as the proof functions are seen as primitive operations and they cannot be declared after the full record declaration, yet they depend on the record type.

* Hybrid approach

    Include tagged components which should make the containing record a by-reference type. This at least solves the problem of guaranteeing by-reference semantics and does not pose a problems with proof functions. This is a bit more work than outlined in the above paper, but seems practical.

    _Things to think about here_: **Derived data**. For instance, the H function in the Crypto.Phelix component takes key material, which surely is sensitive, but as these are simple 32-bit integers these are passed by copy.