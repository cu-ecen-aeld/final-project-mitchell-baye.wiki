# Overview
This page provides an overview of Mitchell's AESD Final Project

# Video Outline
[Video Link](https://drive.google.com/file/d/1DSGbCZn34BdDuDVRFF6Kxk8I30Q2GDjt/view?usp=sharing)

The video demonstrates
 - Setup of DFPlayer module
 - IR Sensor
 - Connecting both to the Raspberry Pi
 - Interaction between the two via IR remote

# Challenges
The most difficult part of the project was setting up a reliable way of connecting to my Raspberry Pi. 

I initially communicated with my device over the serial port and GPIO lines using a FTDI cable connected to my host computer and laptop. This process was very straight forward, however I wanted to eventually allow users, my wife and myself, to connect to the device wirelessly to be able to control the DFPlayer in ways other than via a remote. This presented a number of different challenges:
 - The Raspberry Pi itself was having intermitent connectivity issues
 - A reliable way of being able to connect to the device at my home.
 - A reliable way of being able to connect to the device regardless of network

# Lessons Learned
A number of lessons were learned throughout the development process of my final project. While the coding behind everything was not the most complex, the organization and deployment of the yocto image onto the Raspberry Pi brought with it a number of roadblocks that resulted in a larger appreciation for the embedded process and development. I had to keep my code base more organized then I have needed in the past for single process projects and I learned a number of new techniques to deploy my changes to my Raspberry Pi beyond reflashing the image repeatedly.  