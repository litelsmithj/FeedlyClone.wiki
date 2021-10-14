HTML:
GET / StaticPagesController#root

API Endpoints:
users-
GET /api/users - returns the user information of displayed feeds and for the User Search feature
POST /api/users - sign up

session-
POST /api/session - log in
DELETE /api/session - log out

feeds-
GET /api/feeds - returns relevant feeds (filtered by data/params)
GET /api/feeds/:id - returns feed
POST /api/feeds- creates a feed
PATCH /api/feeds/:id - edit a feed
DELETE /api/feeds/:id - remove a feed
GET /api/feeds/:id/articles - returns relevant articles (filtered by data/params)
GET /api/feeds/:id/article/:article_id - returns article

sources-
GET /api/sources- returns relevant sources (filtered by data/params)
GET /api/sources/:id - returns source
POST /api/sources- creates a source
PATCH /api/sources/:id - edit a source
DELETE /api/sources/:id - remove a source
GET /api/sources/:id/articles - returns relevant articles (filtered by data/params)
GET /api/sources/:id/article/:article_id - returns article

articles-
MAYBE: GET /api/articles- returns relevant articles (filtered by data/params)
MAYBE: GET /api/articles/:id - returns article
POST /api/articles- creates a article
PATCH /api/articles/:id - edit a article
DELETE /api/articles/:id - remove a article

Note: 