

Technical Linxo documentation

1.Schedule

I spent 6 hours working on the project :

    2 hours of building up the project Skeleton Choice & implementation of libraries Fake online REST API
    Album screen : 1h
    Gallery screen : 1h
    Polishing : 1h (Refactoring, clean code, several tests on different devices)

2.Libaries

    Okhttp : Request/response API tools. I used it to perform different request to the Fake API and manage datas.
    RxJava : Asynchronous calls.
    Picasso : Loading online images into views.

Those libraries are used to gain legibility and/or saving time. The others are used in an aesthetics way. Butterknife isn't mentioned before, as it is used for readability comfort.

3.Features

    MVP architecture, allowing for clean code & organization
    Inheritance to provide basic functions to child classes. As an example, the loader is used on child classes, and defined on BaseActivity.
    Usage of ressource file to improve research and readability.
    Code in english as it improves maintainability.

4.Suggestion

Additionnal features :

    Displaying images in fullscreen from the gallery on click.
    Filter system to allow research on albums and galleries.
    Tags system to improve research functions.

