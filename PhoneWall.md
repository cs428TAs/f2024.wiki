## Pitch
At BYU residences, very few people have large screens to watch media on. However, almost almost everyone has a phone or a tablet. What if these devices could be pooled to create a large screen. A mock is attached below. This would not be ideal for real-time content, but would work great as a video player. One device would act as the host and share the video and coordinate (arrange, etc.) the other devices during setup.

![PhoneWall](https://github.com/user-attachments/assets/aba112e2-f6ef-41eb-8cd7-1395d013eeed)

## Components
* A server to serve video and coordinate clients.
* A UI to arrange clients.
  * In the future (post-MVP) this could be done using a camera and computer vision
* A client website or app to run on each device and display the video.

## Challenges
* Real-time communication and video synchronization between clients (how to prevent "tearing").