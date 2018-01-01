[[images/logo-with-text.png]]

1. <a href="#what">What Is Workspace?</a>
2. <a href="#tech">What Is Workspace Built with?</a>

<a name="what" />

## What Is Workspace?

Workspace is a cross-platform desktop application that allows users to configure, manage, and quick-launch application/file windows with ease. Each _window_ in Workspace corresponds to an application/file window and a grouping of _windows_ are called _boards_. Users are able to manage and configure these _boards_ to suit their needs, and once done, each board can be activated to launch all its associated _windows_. Once everything is configured the first time around, launching groups of application/file windows becomes as easy as clicking a button.

_Note: the current release only supports Windows at the moment_

<a name="tech" />

## What Is Workspace built with?

| Technology    | Usage         |
| ------------- |:-------------|
| [![](https://github.com/thechausenone/workspace/wiki/images/angular.jpg)](https://angular.io/)                                                    | Angular is the front-end framework that was used in the development of Workspace. Pretty much all user interaction, along with interaction with the Electron API & Firebase, is handled through Angular.  |
| [![](https://github.com/thechausenone/workspace/wiki/images/electron.png)](https://electronjs.org/)                     | Electron enabled Workspace to be built using web technologies (i.e., Angular, HTML/CSS, Typescript) and then deployed to a desktop environment. It comes with a utility that make packaging the app into an executable possible, along with an API that handles desktop specific interactions.
| [![](https://github.com/thechausenone/workspace/wiki/images/firebase.png)](https://firebase.google.com/)                | Firebase's authentication and real-time database services are used to maintain user data. User's **must** create an account with Workspace and after doing so, they will be able to save their _boards_ and _windows_ to the database.      |
