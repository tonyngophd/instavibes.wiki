                                                              Instavibes


![](giffy.gif)


# About The Project

 **Instavibes** is a social networking application modeled and inspired by _Instagram_. Instavibes incorporates much of the same image-sharing and social network features of instagram while improving much upon it's browser ease of use, and simultaneously expanding on pre-existing Instagram functionality. 

Image hosting for this application utilizes _Amazon Web Services S3 cloud storage_. The backend of Instavibes uses Flask/SQLAlchemy 
with PostgresSQL, allowing for database queries to run efficiently utilizing RESTful API routes. The frontend incorporates React.js with a Redux framework. This enables Instavibes to a have a state management library to optimize both logging changes to data, and persisting data throughout navigation.

***

# Built with

* [Javascript](https://www.javascript.com/)
* [Python](https://www.python.org/)
* [React](https://reactjs.org/)
* [Redux](https://redux.js.org/)
* [SQLAlchemy](https://www.sqlalchemy.org/)

***

# Getting Started

1. Get a free API key at https://aws.amazon.com/s3/

2. Make sure to git clone the repository down to your local IDE
   `git clone https://github.com/suasllc/instavibes.git`
   
3. Install Python packages & dependencies 
   `pipenv install`

4. install NPM packages
   `npm install `

# Modal Feature

We implemented a custom modal component to dynamically navigate and render new Posts/Images throughout the website. 

    const NewPostModal = ({ open, children, onClose }) => {
    if (!open) return null;
    return ReactDOM.createPortal(
    <>
      <div className="new-post-overlay" onClick={onClose}></div>
      <div className="new-post-modal">{children}</div>
    </>,
    document.getElementById("new-post-portal")
     );
    };

# Infinite Scroll

We leveraged an InfiniteScroll feature on our explore page as well as our home page. We wanted to expand on the traditional limitations of web apps and give instavibes a similar encapsulating feeling for the UI. 


    <InfiniteScroll
          className="hashtag-feed"
          dataLength={Object.values(feed).length}
          next={() => setPage(page + 1)}
          hasMore={true}
          loader={
            <Loader
              className="three-dots profile-style"
              type="ThreeDots"
              color="rgb(58,66,105)"
              height={100}
              width={100}
              timeout={1000}
            />
          }
        >
          {Object.values(feed)
            .sort((a, b) =>
              new Date(a.createdAt) < new Date(b.createdAt) ? 1 : -1
            )
            .map((post) => (
              <ProfilePost post={post} key={nanoid()} />
            ))}
        </InfiniteScroll>
      )}




