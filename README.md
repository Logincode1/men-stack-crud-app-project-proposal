# STOCT

## Project Description 

My app is a cloud based personal image hosting tool.
The goal of my app is to allow users to create private repositories of images, allowing for storage and organization of personal photos, photography images, and art.

## Wire Frames

**Home/Login Page**

![image](S2ProjHP.png)

**Profile Page**

![image](S2ProjPP.png)

**View Page**

![image](S2ProjVP.png)


## ERD

![image](S2ProjERDC.png)


# Routes table


| HTTP Method | Path                            | Description                                   |
|-------------|---------------------------------|-----------------------------------------------|
| GET         | /                               | Home page / redirect to images if signed in   |
| GET         | /images                         | List all images for current user              |
| GET         | /auth/sign-in                   | Display form to sign in                       |
| GET         | /auth/sign-up                   | Display form to sign up                       |
| GET         | /images/new                     | Display form to create new image              |
| POST        | /images                         | Create a new image                            |
| GET         | /images/:imageId                | Display a single image                        |
| GET         | /images/:imageId/edit           | Display form to edit image                    |
| PUT         | /images/:imageId                | Update an image                               |
| DELETE      | /images/:imageId                | Delete an image                               |
| GET         | /categories/:categoryId/images  | List images by a given category               |




# User Stories

As a user I want to be able to login to secure page where only I can access my photos urls.

As a user I want to be able to upload photos urls with a title and description.

As a user I want to be able to categorize photo urls.

As a user I want to be able to delete photo urls.

As a user I want to be able to edit photo titles and descriptions.


#### Stretch Goals

As a user I want to be able upload image files.

As a user I want to be able upload video files.

As a user I want to be able upload gifs.

As a user I want to be able to add new categories.

As a user I want to be able to edit categories.


# Timeline - Daily Accountability

#### Monday - Pre planning.

#### Tuesday - Create and get proposal approved.

#### Wednesday - Server setup with auth.

#### Thursday - Routes and pages.

#### Friday - MVP/Submit

## Stretch days

#### Saturday

#### Sunday
