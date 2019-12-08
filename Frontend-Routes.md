The Components in `Tack` are organized as follows:

* `Root`
  * `App`
    * `Navbar`
    * `Sidebar`
    * `Main`

The following Routes, defined in `App` will render as components for Main:

* `/`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/channels/id`
  * `MessageIndex`
     * `MessageIndexItem`
  * `MessageForm`
* `/dmconversations/id`
  * `MessageIndex`
     * `MessageIndexItem`
  * `MessageForm`
