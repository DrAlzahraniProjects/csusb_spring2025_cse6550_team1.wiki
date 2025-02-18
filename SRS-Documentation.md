# Software Requirements Specifications

for

SE CSUSB Study Podcast Assistant

Prepared by

Name: Dhondeti, Sharukh Kumar([sharukhkumar.dhondeti5956@coyote.csusb.edu](mailto:sharukhkumar.dhondeti5956@coyote.csusb.edu))

Group Name: [csusb_spring2025_cse6550_team1](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1)

Instructor: [Dr. Alzahrani, Nabeel](https://www.csusb.edu/faculty/nabeel-alzahrani)

Course: CSE 6550: Software Engineer Concepts Spring 2025

## Table of Contents
 1. [Introduction](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#introduction)  
    1.1 [Purpose](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#purpose)  
    1.2 [Document Conventions](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#document-conventions)  
    1.3 [Intended Audience and Reading Suggestions](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#intended-audience-and-reading-suggestions)  
1.4 [Product Scope](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#product-scope)   
1.5 [References](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#references)  
2. [Overall Description](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#overall-description)  
2.1 [Product Perspective](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#product-perspective)  
2.2 [Product Features](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#product-features)  
2.3 [User Classes and Characteristics](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#user-classes-and-characteristics)  
2.4 [Operating Environment](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#operating-environment)  
2.5 [Design and Implementation Constraints](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team4/wiki/SRS-Documentation#design-and-implementation-constraints)  
2.6 [User Documentation](https://github.com/DrAlzahraniProjects/csusb_fall2024_spring2025_team1/wiki/SRS-Documentation#user-documentation)  
2.7 [Assumptions and Dependencies](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#assumptions-and-dependencies)  
3. [External Interface Requirements](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#external-interface-requirements)  
3.1 [User Interfaces](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#user-interfaces)  
3.2 [Hardware Interfaces](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#hardware-interfaces)  
3.3 [Software Interfaces](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#software-interfaces)  
3.4 [Communication Interfaces](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#communication-interfaces)  
4. [System Features](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#system-features)  
4.1 [System Feature 1: Query Answering](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#system-feature-1-query-answering)  
4.2 [System Feature 2: Feedback Mechanism](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#system-feature-2-feedback-mechanism)  
5. [Other Nonfunctional Requirements](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#other-nonfunctional-requirements)  
5.1 [Performance Requirements](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#performance-requirements)  
5.2 [Safety Requirements](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#safety-requirements)  
5.3 [Security Requirements](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#security-requirements)  
5.4 [Software Quality Attributes](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#software-quality-attributes)  
[Other Requirements](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#other-requirements)  
[Appendices](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#appendices)  
# 1. Introduction
 This Software Requirements Specification (SRS) document describes the requirements and specifications for the CSUSB Study Podcast Assistant is an AI chatbot designed to help students and faculty interact with CSUSB study podcasts. Users can upload podcast PDFs, and the assistant generates relevant answers to their queries in under three seconds. It uses AI to process the content, provides citations, and allows users to rate responses. The system also implements rate-limiting to manage server resources. Built with Python and Docker, this tool enhances the learning experience by offering quick, accurate answers to podcast-related questions.
