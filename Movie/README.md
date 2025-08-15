# Movie Database Application

A full-stack movie database application built with Next.js, using MongoDB for data storage and Cloudinary for image uploads.

## Features

- User authentication with JWT tokens
- Complete movie CRUD operations
- Image upload for movie posters using Cloudinary
- Search and filter movies
- Pagination support
- Responsive design
- Modern UI with Tailwind CSS and shadcn/ui

## Tech Stack

- **Frontend & Backend**: Next.js 15 with App Router
- **Database**: MongoDB
- **Authentication**: JWT tokens with bcrypt
- **Image Storage**: Cloudinary
- **Styling**: Tailwind CSS with shadcn/ui components
- **Language**: TypeScript

## Getting Started

### Prerequisites
- Node.js 18+
- MongoDB (local or Atlas)
- Cloudinary account (free tier available)

### Installation

1. **Clone the repository**
   \`\`\`bash
   git clone <repository-url>
   cd movie-database-app
   \`\`\`

2. **Install Dependencies**
   \`\`\`bash
   npm install
   \`\`\`

3. **Environment Setup**
   
   Create `.env.local` file in the root directory:
   \`\`\`env
   # MongoDB Connection
   MONGODB_URI=mongodb://localhost:27017/movie-database
   # OR for MongoDB Atlas:
   # MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/movie-database

   # JWT Secret for authentication
   JWT_SECRET=your-super-secret-jwt-key-change-this-in-production

   # Cloudinary Configuration (get from cloudinary.com)
   CLOUDINARY_CLOUD_NAME=your-cloudinary-cloud-name
   CLOUDINARY_API_KEY=your-cloudinary-api-key
   CLOUDINARY_API_SECRET=your-cloudinary-api-secret
   \`\`\`

4. **Start MongoDB**
   \`\`\`bash
   # If using local MongoDB
   mongod
   \`\`\`

5. **Start the Application**
   \`\`\`bash
   npm run dev
   \`\`\`

6. **Access the Application**
   Open [http://localhost:3000](http://localhost:3000) in your browser

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user profile
- `POST /api/auth/logout` - Logout user

### Movies
- `GET /api/movies` - Get all movies (with pagination and search)
- `POST /api/movies` - Create new movie
- `GET /api/movies/[id]` - Get movie by ID
- `PUT /api/movies/[id]` - Update movie
- `DELETE /api/movies/[id]` - Delete movie

### Upload
- `POST /api/upload` - Upload movie poster image

## Usage

1. **Register/Login**: Create an account or login with existing credentials
2. **Add Movies**: Click "Add Movie" to create new movie entries
3. **Upload Posters**: Drag and drop or click to upload movie poster images
4. **Search**: Use the search bar to find specific movies
5. **Edit/Delete**: Use the action buttons on movie cards to modify entries

## Project Structure

\`\`\`
├── app/                    # Next.js app directory
│   ├── api/               # API routes
│   │   ├── auth/          # Authentication endpoints
│   │   ├── movies/        # Movie CRUD endpoints
│   │   └── upload/        # Image upload endpoint
│   ├── movies/            # Movie pages
│   ├── globals.css        # Global styles
│   ├── layout.tsx         # Root layout
│   └── page.tsx           # Home page
├── components/            # React components
│   ├── auth/              # Authentication components
│   ├── movies/            # Movie-related components
│   ├── layout/            # Layout components
│   └── ui/                # shadcn/ui components
├── lib/                   # Utilities and configurations
│   ├── models/            # MongoDB models
│   ├── api-client.ts      # API client
│   ├── auth.ts            # Authentication utilities
│   ├── auth-context.tsx   # Auth context provider
│   ├── mongodb.ts         # MongoDB connection
│   ├── types.ts           # TypeScript interfaces
│   └── utils.ts           # Utility functions
└── package.json           # Dependencies and scripts
\`\`\`

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `MONGODB_URI` | MongoDB connection string | Yes |
| `JWT_SECRET` | Secret key for JWT tokens | Yes |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name | Yes |
| `CLOUDINARY_API_KEY` | Cloudinary API key | Yes |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret | Yes |

## Deployment

### Vercel (Recommended)
1. Push your code to GitHub
2. Connect your repository to Vercel
3. Add environment variables in Vercel dashboard
4. Deploy automatically

### Other Platforms
1. Build the application: `npm run build`
2. Set environment variables
3. Start the production server: `npm start`

## Development

### Available Scripts
- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint

### Adding New Features
1. Create API routes in `app/api/`
2. Add components in `components/`
3. Update types in `lib/types.ts`
4. Test thoroughly

## Troubleshooting

### Common Issues
1. **MongoDB Connection**: Ensure MongoDB is running and connection string is correct
2. **Cloudinary Upload**: Verify API credentials and check file size limits
3. **Authentication**: Clear browser storage if experiencing login issues

### Getting Help
- Check the console for error messages
- Verify environment variables are set correctly
- Ensure all dependencies are installed

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.
