# Online Course Admin

A role-based administration dashboard for managing an online course platform. Built with React and Vite, the application provides tools for course management, batches, lectures, assignments, announcements, student registrations, support tickets, and user administration.

**Live demo:** https://online-course-admin-three.vercel.app

## Features

- Dashboard with platform statistics and activity overview
- Role-based authentication and protected routes
- User management for super admins and administrators
- Teacher, coordinator, and student administration
- Course creation, editing, and course details
- Batch creation and student enrollment
- Lecture management and lecture sessions
- Assignment creation, editing, and submission tracking
- Announcements and rich-text content
- Student registration management
- Support ticket viewing and resolution
- Profile management and password reset
- Responsive dashboard navigation
- Upload progress feedback

## Supported Roles

| Role | Access |
| --- | --- |
| Super Admin | Full platform administration |
| Admin | User, batch, and course administration |
| Coordinator | Batch and student coordination |
| Teacher | Course, lecture, and assignment management |
| Student | Role-protected platform features |

## Tech Stack

- React 19
- React Router DOM 7
- Vite 7
- Tailwind CSS 4
- Axios
- Lucide React
- DOMPurify
- ESLint 9

## Project Structure

```text
online-course-admin/
├── public/                 # Favicons and public assets
├── src/
│   ├── assets/             # Static source assets
│   ├── components/         # Reusable UI and route components
│   ├── context/            # Authentication and upload contexts
│   ├── layout/             # Dashboard layout
│   ├── pages/              # Application route pages
│   ├── utils/              # API clients and helper utilities
│   ├── App.jsx             # Route configuration
│   ├── index.css           # Global styles
│   └── main.jsx            # Application entry point
├── .env.example
├── eslint.config.js
├── package.json
├── vite.config.js
└── vercel.json
