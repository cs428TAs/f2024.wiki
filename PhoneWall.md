Proposal by Alden Howard (ach222@byu.edu)

## Pitch
At BYU residences, very few people have large screens to watch media on. However, almost almost everyone has a phone or a tablet. What if these devices could be pooled to create a large screen. This would not be ideal for real-time content, but would work great as a video player. One device would act as the host and share the video and coordinate (arrange, etc.) the other devices during setup. The other devices would be arranged in a grid and regions of the video would be played on each device so as to form a larger screen.

## Mock
![PhoneWall](https://github.com/user-attachments/assets/aba112e2-f6ef-41eb-8cd7-1395d013eeed)

## Features
* Device group / session creation.
* Physical device arrangement mapping.
* Video source selection.
* Video playback management.

## Components
* A server to serve video and coordinate clients.
* A website or app to arrange clients.
  * In the future (post-MVP) this could be done using a camera and computer vision
* A client website or app to run on each device and display the video.

## Challenges
* Real-time communication and video synchronization between clients (how to prevent "tearing").