# Homepage

When viewing the landing page, I should see an image that occupies the entire viewport width and height with a black arrow on a contrasting white background that points down, letting me know I can tap or click it to a scroll position where the image is now out of view and I’m on a standard looking webpage.  This way the photograph will not be clipped by a header, but users will still have the ability to reach those options with a simple click or tap.

The image could eventually be a carousel of automatically changing images that come from the top rated posts but for MVP it could be a single image.

The image(s) should fit the dimensions of the user’s device, so portrait image(s) for mobile screens and landscape image(s) for larger screens

Once scrolled past the image the user should see create an account and sign back in options
 Below that they should see all the posts for the site, paginated and sorted by newest first.  Eventually it would be cool to have the ability to sort them by highest number of favorites

Below that there should be a brief statement of the site’s mission

Below that and at the bottom of every page, there should be a footer with some helpful links to wildlife conservation sites, wildlife photography equipment, and outdoor gear



# User Options

Once I’m logged in, the button on the splash page image should disappear and I want to be able to see a header that is fixed to the top of the viewport.  This header should stay visible no matter what page I’m on provided I am logged in.  When logging out, the user should be redirected to the landing page, scrolled to the top, and the header should vanish, but the button that directs the user to scroll down with a click should reappear.

The logged-in header should allow me to access a menu of options including:

- A logo in the top left that always redirects me back to the homepage with the header visible.

- My Profile: a button that links to a page that displays what people see whenever they click on my username. The My Profile page should include: 

    - An edit profile button that opens a modal for quick, easy editing*
    - My avatar 
    - My location
    - The number of years that I’ve been a wildlife photographer
    - My favorite subject to shoot
    

- My Posts: a button that links to a page that displays a list of all my posts, as tiles with edit and delete buttons next to or underneath each tile

- My Loved Posts: a button that links to a page that displays a grid of clickable post-image tiles that when clicked take you to that post’s details page.  Possibly with a remove/unlove button next to each

*Edit Profile Modal - modal that displays a form pre-populated with details I’ve already entered, or blank if I haven’t yet entered them.  Would be able to update from this form and successful update would close the modal, displaying the new details right on the same My Profile page without needing a refresh.




# Posts


## Create
Once I’m logged in, I want to see a button that allows me to create my own post.  The button should take me to a form where I’m able to enter the following information:

- a required title for the post 
- a required image to upload through a file input element
- an optional caption to display under the photo
- subject of the image - this is something the Wildlife Insights AI could help with eventually
- optional lat. and lng. fields that would allow other photographers to know exactly where I was when I captured the shot
- an optional  time of day (string) field also to help photographers know what part of the day I saw the subject of the photo
- an optional date that the photo was taken 
- optional tags that can be used to help my photo be found more easily in a search — WISHLIST

There should be a button at the bottom of the form that submits it and says Create My Post or something to that effect
Upon client side validation passing the post should be created and I should be redirected to that post’s details page

## Read

- On the homepage, I should be able to see clickable image tiles for all posts, paginated and sorted by newest first
- If I’m on a specific photographer’s page I should be able to see their profile plus all the posts they have made, also paginated and sorted by newest first
- Clicking any of post’s image tile should take me to the post’s details page
- There should be a button to sort the posts that have the most favorites, both on the homepage and on a photographer’s profile page


## Update

All the fields available in create, but pre-populated with any existing data, except for the image upload.  We should only be updating metadata; not the post itself, which is represented by its image.  To change an image, we would have to delete the post and create a new one.

I’d like editing a post to be done through a modal, not a separate route.  When the modal closes, it confirms the update has happened and the user should see their
updated metadata surrounding the post that was edited.

## Delete

I should be able to click a delete button and then confirm or cancel.  If confirmed, the post should be removed from My Posts and should not show up in any searches or appear on the landing page


# Comments

## Create

Once I’m logged in, I want to see a button on any post’s details page that allows me to add a comment.  The button should take me to a form where I’m able to enter the following information:

- required text for the comment represented by a textarea input

There should be a button at the bottom of the form that submits it and says Add Comment or something to that effect
Upon client side validation passing, the comment should be created and should immediately appear under that post

## Read

On any post’s details page, I want to be able to see any comments that have been left for that comment.  They should display the comment text, the user
who left the comment, and the date of the comment in a human readable format.

## Update

Comment text should be pre-populated with existing comment.  Upon successful client side validation, comment should immediately update.


## Delete

I should be able to click a delete button next to any comment I added without confirmation needed.  If that button is clicked, the comment should immediately disappear.

# Favorites

## Create

Once logged in, I should be able to tap/click a heart icon to favorite any post.  Once that happens, that post should be added to the My Favorites section of my user menu

## Read

If I go to the My Favorites section of the user menu, I should be able to see any posts I have favorited.  I should also see a filled in heart icon on any post details page if I have marked that post as a favorite

## Delete

If I tap/click the heart icon on any post that was already favorited, it should unfavorite it.  I should be able to do this from either a post’s details page or the My Favorites page.



# Google Maps API Pins 


## Create

Similar to creating a post but one note - client side validation should block a create post form from being submitted with a lat field but not a lng field or vice versa.  Either both fields or neither should exist.

## Read

For any post that included the optional lat and lng fields, I should see a square map provided by the Google Maps API with a pin marking where the photo was taken so that if I want to try to capture the same subject, I can do so.  This would be most practical for photographs taken close to the current user’s location but the feature should be available for any post that includes the lat and lng fields.



# Messages

## Create

I should be able to send a message to any photographer through their profile page.
The message should appear in the recipient’s inbox and the sender’s outbox

## Read

I should be able to access any message sent to me by clicking/tapping on an inbox. 
I should be able to open the message and read its contents, and see who sent it to me.
I should be able to view any message I sent in my outbox

## Update

A message’s text cannot be edited once sent however a message should be able to be marked as read once it is opened by its intended recipient
This read/unread status should also be visible in the sender’s outbox

## Delete

I should be able to delete any message from my inbox, but that wouldn’t delete it from the sender’s outbox
I should be able to delete any message from my outbox, but that wouldn’t delete it from the recipient’s inbox if it has been read
I should be able to unsend (delete) any message from my outbox and it should delete from the recipient’s inbox if it has not yet been read


# Insight Wildlife AI API

This feature would be used to verify that any image reaching the server as part of a post request must have a wildlife subject (not blank or human).
Any image that fails should return a helpful error message informing the user that their post must contain wildlife (animals, birds, insects)
The feature would also help to identify animals in the images in case the photographer is not sure of what they photographed.  The AI model may also not know and would return “No CV Result” if that’s the case.
