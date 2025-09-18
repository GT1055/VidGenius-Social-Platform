# 📱 VidGenius Social - Social Media Management Platform

> Advanced Social Media Management Microservice for YouTube Creators

VidGenius Social is a comprehensive social media management platform designed specifically for YouTube creators and content managers. It provides automated posting, multi-platform distribution, analytics tracking, and intelligent content generation across all major social media platforms.

## ✨ Key Features

### 🚀 Multi-Platform Automation
- **Automated Cross-Posting** - Distribute content across Twitter, Instagram, Facebook, LinkedIn, and YouTube
- **Intelligent Scheduling** - AI-powered optimal posting times for maximum engagement
- **Bulk Content Management** - Handle multiple videos and posts efficiently
- **Platform-Specific Optimization** - Customize content for each platform's requirements

### 🎯 Content Generation Engine
- **AI-Powered Content Creation** - Generate engaging post descriptions using GPT-4
- **Smart Hashtag Generation** - Trending and relevant hashtag suggestions
- **Multi-Language Support** - Create content in multiple languages
- **Template System** - Customizable post templates for consistent branding

### 📊 Analytics & Insights
- **Cross-Platform Analytics** - Track performance across all connected platforms
- **Engagement Metrics** - Monitor likes, shares, comments, and impressions
- **ROI Tracking** - Measure content performance and audience growth
- **Custom Reports** - Generate detailed analytics reports

### 🔐 Enterprise Security
- **OAuth 2.0 Integration** - Secure platform authentication
- **JWT Token Management** - Enterprise-grade security
- **Rate Limit Management** - Respect platform API limits
- **Data Encryption** - End-to-end data protection

## 🏗️ Technical Architecture

### Backend Framework
- **FastAPI** - High-performance async API framework
- **Python 3.11** - Latest stable Python version
- **SQLAlchemy** - Advanced database ORM
- **Celery** - Distributed task processing

### Database & Storage
- **PostgreSQL** - Primary database for accounts, posts, and analytics
- **Redis** - Caching, sessions, and message queuing
- **AWS S3** - Media storage and CDN
- **AWS Secrets Manager** - Secure credential management

### Social Media Integration
- **Twitter API v2** - Tweet posting and engagement tracking
- **Instagram Graph API** - Stories, posts, and Reels
- **Facebook Graph API** - Page management and posting
- **LinkedIn API** - Professional content sharing
- **YouTube Data API v3** - Community posts and channel management

## 🚀 Quick Start

### Prerequisites
- Python 3.11+
- PostgreSQL 13+
- Redis 6+
- Docker (optional)

### Installation

1. **Clone the repository**:
```bash
git clone https://github.com/GT1055/VidGenius-Social.git
cd VidGenius-Social
```

2. **Install dependencies**:
```bash
pip install -r requirements.txt
```

3. **Set up environment variables**:
```bash
cp .env.example .env
# Edit .env with your configuration
```

4. **Initialize the database**:
```bash
alembic upgrade head
```

5. **Start the application**:
```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### Docker Deployment
```bash
docker-compose up --build
```

## 📚 API Documentation

### Authentication Endpoints
- `POST /auth/verify` - Verify JWT token from VidGenius Core
- `GET /auth/status` - Check authentication status

### Social Media Account Management
- `GET /accounts` - List all connected social media accounts
- `POST /accounts/connect/{platform}` - Initiate OAuth connection
- `POST /accounts/callback/{platform}` - Handle OAuth callback
- `DELETE /accounts/{account_id}` - Disconnect social media account

### Content Generation
- `POST /content/generate` - Generate post content from video data
- `POST /content/translate` - Translate content to multiple languages
- `GET /hashtags/trending/{platform}` - Get trending hashtags
- `POST /hashtags/generate` - Generate relevant hashtags for content

### Post Management
- `POST /posts/schedule` - Schedule posts across platforms
- `GET /posts/scheduled` - List all scheduled posts
- `PUT /posts/{post_id}` - Update scheduled post
- `DELETE /posts/{post_id}` - Cancel scheduled post
- `POST /posts/publish-now` - Publish content immediately

### Analytics & Reporting
- `GET /analytics/posts/{post_id}` - Get individual post performance
- `GET /analytics/overview` - Dashboard overview metrics
- `GET /analytics/platforms` - Compare performance across platforms
- `GET /analytics/export` - Export analytics data

## 🔧 Configuration

### Environment Variables
```env
# Application Settings
APP_NAME=VidGenius Social
APP_VERSION=1.0.0
DEBUG=False
HOST=0.0.0.0
PORT=8000

# Database Configuration
DATABASE_URL=postgresql://username:password@localhost:5432/vidgenius_social
REDIS_URL=redis://localhost:6379/0

# Social Media API Keys
TWITTER_API_KEY=your_twitter_api_key
TWITTER_API_SECRET=your_twitter_api_secret
FACEBOOK_APP_ID=your_facebook_app_id
FACEBOOK_APP_SECRET=your_facebook_app_secret
INSTAGRAM_APP_ID=your_instagram_app_id
LINKEDIN_CLIENT_ID=your_linkedin_client_id
YOUTUBE_CLIENT_ID=your_youtube_client_id

# AI Services
OPENAI_API_KEY=your_openai_api_key

# AWS Configuration
AWS_ACCESS_KEY_ID=your_aws_access_key
AWS_SECRET_ACCESS_KEY=your_aws_secret_key
AWS_S3_BUCKET=vidgenius-social-media
```

## 📊 Database Schema

### Core Tables
- **social_accounts** - Connected social media accounts
- **post_templates** - Reusable content templates
- **scheduled_posts** - Queued and published posts
- **post_analytics** - Performance metrics and engagement data
- **content_templates** - AI-generated content patterns

## 🔄 Integration with VidGenius Core

### Event-Driven Architecture
- **Incoming Events**: Video published, thumbnail updated, analytics updated
- **Outgoing Events**: Post published, engagement metrics, cross-platform performance

### Shared Services
- **User Authentication** - JWT token validation
- **Database** - Shared PostgreSQL instance
- **Caching** - Shared Redis instance
- **Media Storage** - Shared AWS S3 bucket

## 📈 Performance & Scaling

### Optimization Features
- **Async Processing** - Non-blocking API operations
- **Intelligent Caching** - Redis-based caching strategy
- **Rate Limit Management** - Automatic API rate limit handling
- **Batch Operations** - Efficient bulk processing

### Monitoring
- **Health Checks** - Application and dependency monitoring
- **Performance Metrics** - API response times and throughput
- **Error Tracking** - Comprehensive error logging and alerting
- **Analytics Dashboard** - Real-time performance insights

## 🛡️ Security Features

### Data Protection
- **OAuth 2.0** - Secure social media authentication
- **JWT Tokens** - Stateless authentication
- **Data Encryption** - At-rest and in-transit encryption
- **Input Validation** - Comprehensive request validation

### Compliance
- **GDPR Compliance** - User data protection
- **API Security** - Rate limiting and abuse prevention
- **Audit Logging** - Complete action audit trail

## 🚀 Deployment Options

### Cloud Deployment (AWS)
- **ECS Fargate** - Containerized microservice deployment
- **RDS PostgreSQL** - Managed database service
- **ElastiCache Redis** - Managed caching service
- **Application Load Balancer** - High-availability load distribution

### Docker Compose (Development)
```bash
docker-compose up --build
```

### Kubernetes (Production)
```bash
kubectl apply -f k8s/
```

## 📞 API Usage Examples

### Schedule a Cross-Platform Post
```python
import requests

# Schedule post across multiple platforms
response = requests.post('http://localhost:8000/posts/schedule',
    json={
        "video_id": "uuid",
        "platforms": ["twitter", "instagram", "facebook"],
        "content": "Check out my latest video! 🎥",
        "hashtags": ["#youtube", "#content", "#creator"],
        "scheduled_at": "2024-01-01T15:00:00Z",
        "auto_optimize": True
    },
    headers={"Authorization": "Bearer your_jwt_token"}
)
```

### Generate Content from Video
```python
# Generate optimized content for specific platform
response = requests.post('http://localhost:8000/content/generate',
    json={
        "video_data": {
            "title": "Amazing Tutorial",
            "description": "Learn something new today",
            "tags": ["tutorial", "education"]
        },
        "platform": "twitter",
        "tone": "engaging",
        "include_hashtags": True
    }
)
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit changes: `git commit -m 'Add amazing feature'`
4. Push to branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

- **Documentation**: [Full API Documentation](https://docs.vidgenius.ai/social)
- **Issues**: [GitHub Issues](https://github.com/GT1055/VidGenius-Social/issues)
- **Discord**: [VidGenius Community](https://discord.gg/vidgenius)
- **Email**: support@vidgenius.ai

---

**Built with ❤️ for YouTube creators and content managers worldwide**

🎯 *Maximize your social media reach with intelligent automation*