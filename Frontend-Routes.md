# Frontend Components:
+ Root
  * App
    * Nav Header
      * Nav Links
    * [Main Component]

# When Logged Out:
+ `/`
  * `Nav Header`
    * `Nav Links`
      * Sign in (modal)
    * [Main Component]
      * `storyTrendingIndexContainer`
        * 4 Trending Stories

  *  `/stories/:storyId`
     * [Main Component]
       * Title
       * Body
       * `clapIndex`(modal)
       * `reponseIndex` (modal)
  * `users/:userId`
    * [Main Component]
      * storyIndex
    * `/users/:userId/about`
      * redirect to user's about page

# When Logged In:
+ `/`
  * `Side Nav`
    * navigation links
  * [Main Component]
    * `storyIndexContainer`
      * `storyIndex`
    * `followedWritersStoryIndex`
* `/users/:userId`
  * [Main Component]
    * `storyIndex`
  * `/users/:userId/about`
  * redirect to user's about page
* `stories/:storyId`
  * [Main Component]
    * title
    * body
    * `clapIndex`(modal)
    * `reponseIndex` (modal)
* `/stories/create`
  * post story button
  * [Main Component]
    * `storyForm`
      * title
      * body
    * `storyPreviewShow` (modal)

# Modals:
* Sign in
* responseIndex
* clapIndex
* storyPreviewShow





