# Intro
Simple stackable modal dialogThe FloriaDialog component is defined in /floria.v2.0/module-dialog.js.

# Create a dialog

```js
var _popupDialog = new FloriaDialog("SOME_ID");
```

Creating a dialog is not trivial and often, dialogs are needed repeatedly, so it's generally preferred to create a variable as a page-level vs re-creating a dialog on any given event.

# Show a dialog

```js
_popupDialog.show("This is a title", null, 1, 0.95, function(cntId) {
   document.getElementById(cntId).innerHTML = "This is the contents inside the dialog";
});
```
The show() method takes:
  - a title
  - an optional Url. If specified, the contents of the dialog will be obtained from that URL which is expected to return an HTML fragment (i.e., not a full HTML document). Additionally, the rendering function handler if passed will be ignored.
  - a width and height ratio from 0 to 1 (any value less than 0.2 will be set to 0.2 and any value higher than .98 will be set to .98)
  - a rendering function handler that will be called when the dialog is ready to render its contents. This rendering method is only used if URL is empty.


# Popup lifecycle

The way popups work is that you create one popup and reuse it across multiple purposes. Only if you need multiple layers of popups would you create multiple instances. So the life-cycle for one dialog is typically:
- Create
- Show
- Hide
- Show
- Hide
- etc...



- The show() function is heavily used and easy to understand.
- The hide() method allows to programmatically close the dialog. It is not often used in practice because most of the times, users close the dialog via the close-icon top-left. But in some cases, such as form submissions, pickers and so on, the dialog is closed programmatically based on a user action.
- The setOnHide(callbackFunc) allows you to set a handler to be called back when the dialog is closed, via any method.

So you have to use setOnHide. But note one thing: you have to setOnHide every single time before you call show(), and when you are called, you must then unset (by calling setOnHide(null). Because dialogs are often reused, you don't want to leave a onHide handler between invocations which could be over completely different actual dialogs for the end user.

Case in point, in /GarudaWebDynamic/WebContent/apps/aps/module-configs.js, check all the places where show() is called:
- Clinician Schedules
- Payor Mix
- selectReferralPatient
- selectSepsisPatient (i.e., Episode Monitoring)

None of those logical dialogs can be open at the same time so they all use the same resource. So, if you set an onHide handler for Referral but do not cleanup afterwards, when the user invoked Clinician Schedules for instance, the handler you set for Referral will be invoked again. That is not good.

So basic mockup code will be:
```js
   _popupDialog.setOnHideHandler(function() {
        // do the stuff you need to do at the closing of dialog "Blah".
        // unset the handler
        _popupDialog.setOnHideHandler();
   });
   _popupDialog.show("Blah", null, 1, 0.95, function(cntId) {
        // do the stuff you need to do at the showing of dialog "Blah".
        // do rendering stuff
   });

```

For our purpose, both Referral and Sepsis need to have this implemented, and for now, do not worry about "context" and use "Referral Ticker" and "Episode Monitoring" as values to write to the UserPatientSelection table (can't remember if we decided on a name... Need to settle on one and document. I am not in love with "UserPatientSelection", so do offer some suggestions :)

