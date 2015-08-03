# API Reference

## View image

`GET /api/image/view/:id`

**Response:**

    {
        "_id"         : "kXhKyt8RgOUhgcHRhABPrF",
        "title"       : "image_title",
        "path"        : "kXhKyt8RgOUhgcHRhABPrF.png",
        "description" : "image description",
        "time"        : 1437847674806,
        "updated"     : 1438474024615,
        "likes"       : 1,
        "tags"        : [ "#first", "#hashtag" ] ,
        "comments"    : [ "great post!", "love it" ]
    }

## View recent images

`GET /api/image/recent`

**Response:**

List of `10` most recently updated posts

## Update a post

### Like

`POST /api/image/:id`

**Params:**

Like the picture: `like=true`

Post a comment: `comment=[comment text]`

## Upload a post

`POST /api/image/upload`

**Params:**

* Image
* Title
* Description
