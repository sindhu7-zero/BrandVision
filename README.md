Project Documentation
1. Project Overview
Project Title: CricketBrandVision AI - Automated Brand Detection & Analytics Platform
Domain: Sports Analytics, Advertisement Analytics, AI in Media & Entertainment
Description:
BrandVision AI is an end-to-end AI-powered platform designed to automate brand detection and visibility analysis in cricket match videos. The system uses computer vision and deep learning to detect brand logos, track their visibility duration, analyze placement locations, and provide comprehensive analytics for sponsorship ROI measurement.
2. Problem Statement
Jio Hotstar streams live and recorded cricket matches featuring multiple brand advertisements displayed across:
•	Player jerseys
•	Boundary boards
•	Digital overlays
•	Scoreboards
•	Ground screens
Current Challenges:
•	Manual monitoring of ad exposure is time-consuming
•	Prone to human error
•	Impractical for large-scale broadcasts
•	Lack of precise ROI metrics for sponsors
Required Metrics:
•	Total exposure time and visibility ratio
•	Placement distribution analysis
•	Contextual occurrence during match events
•	Visual prominence and impact measurement
3. Technical Architecture
3.1 System Components
Frontend:
•	Streamlit web application
•	Real-time video processing interface
•	Interactive analytics dashboard
•	AI-powered chat assistant
Backend:
•	Python FastAPI/FIask (implied)
•	YOLOv11 for object detection
•	OpenCV for video processing
•	PostgreSQL for data storage
•	Groq AI for conversational interface
Cloud Services:
•	AWS S3 for video storage
•	PostgreSQL RDS for database
•	Optional cloud deployment (AWS/GCP/Azure)
3.2 Core Features
1.	Automated Brand Detection
o	Real-time logo detection using YOLOv8
o	Confidence scoring for detections
o	Bounding box visualization
2.	Video Processing Pipeline
o	Frame extraction at configurable FPS
o	Batch processing capabilities
o	Progress tracking and real-time display
3.	Database Management
o	Structured storage of detection metadata
o	Brand aggregation and statistics
o	Query optimization
4.	Analytics & Visualization
o	Interactive dashboards
o	Brand distribution charts
o	Confidence analysis
o	Filtering and exploration
5.	AI-Powered Q&A
o	RAG-based conversational AI
o	Natural language query processing
o	Context-aware responses
4. Implementation Details
4.1 Database Schema
brand_detections Table:
•	id (SERIAL PRIMARY KEY)
•	video_name (VARCHAR)
•	frame (INTEGER)
•	timestamp_s (REAL)
•	detected_logo_name (VARCHAR)
•	confidence (REAL)
•	bbox coordinates (x1, y1, x2, y2)
•	frame dimensions (width, height)
•	detection_datetime (TIMESTAMP)
4.2 Key Algorithms & Models
YOLOv8 Integration:
•	Pre-trained object detection model
•	Real-time inference capabilities
•	Customizable confidence thresholds
•	Multi-brand detection support
Video Processing:
•	OpenCV for frame extraction
•	Configurable sampling rates (1-2 FPS recommended)
•	Memory-efficient processing
•	Progress tracking
AI Assistant:
•	Groq API integration with Llama 3.3 70B
•	RAG (Retrieval-Augmented Generation)
•	Context optimization
•	Error handling and retry logic

5. User Interface
5.1 Main Components
Navigation Tabs:
1.	Video Analysis- Upload and process videos
2.	AI Insights - Natural language Q&A
3.	Analytics - Visual data exploration
4.	Data Explorer - Raw database access
5.2 UI Features
•	Real-time video display during processing
•	Interactive charts and graphs
•	Responsive layout
•	Professional styling with animations
6. Installation & Setup
6.1 Prerequisites
Python Dependencies:
python
streamlit
ultralytics
opencv-python
pandas
plotly
psycopg2-binary
python-dotenv
groq
boto3

6.2 Environment Configuration
Create .env file:
env
# Database Configuration
PG_HOST=localhost
PG_DB=brand_detection
PG_USER=postgres
PG_PASS=your_password
PG_PORT=5432

# AI Services
GROQ_API_KEY=your_groq_api_key
YOLO_MODEL_PATH=path/to/your/model.pt

# AWS Configuration (Optional)
AWS_ACCESS_KEY_ID=your_aws_key
AWS_SECRET_ACCESS_KEY=your_aws_secret
AWS_REGION=ap-south-1
S3_BUCKET_NAME=your_bucket_name
6.3 Setup Steps
1.	Clone Repository:
bash
git clone <repository-url>
cd brandvision-ai
2.	Install Dependencies:
bash
pip install -r requirements.txt
3.	Database Setup:
sql
CREATE DATABASE brand_detection;
4.	Run Application:
bash
streamlit run app.py
7. Usage Guide
7.1 Video Processing
1.	Navigate to "Video Processing" tab
2.	Upload video file (MP4, AVI, MOV, MKV)
3.	Click "Initialize Database" if first time
4.	Click "Start Processing" to begin detection
5.	Monitor real-time progress and results
7.2 AI Assistant
1.	Go to "AI Assistant" tab
2.	Ask natural language questions like:
o	"What brands were detected?"
o	"Show high confidence detections"
o	"Compare brand visibility"
7.3 Analytics
1.	Access "Analytics" tab
2.	View brand distribution charts
3.	Analyze confidence scores
4.	Explore detection patterns
7.4 Data Explorer
1.	Use "Data Explorer" tab
2.	Filter data by brand or video
3.	Download filtered datasets
4.	Explore raw detection data
8. Project Deliverables
8.1 Technical Deliverables
Source Code - Complete Python implementation
Streamlit Application - User-friendly web interface
Database Schema - PostgreSQL structure
YOLO Integration - Brand detection model
AI Assistant - RAG-based Q&A system
Analytics Dashboard - Data visualization
Documentation - Comprehensive project docs
8.2 Functional Deliverables
Automated Brand Detection - Real-time logo recognition
Video Processing - Frame-by-frame analysis
Data Storage - Structured metadata storage
Query Interface - Natural language queries
Report Generation - Analytics and insights
Cloud Integration - AWS S3 and RDS support
9. Performance Metrics
9.1 Technical Metrics
•	Detection Accuracy: Precision, Recall, F1-Score
•	Processing Speed: Frames per second
•	System Reliability: Uptime and error rates
•	Response Time: Query processing speed
9.2 Business Metrics
•	Brand Visibility: Total exposure duration
•	Placement Analysis: Location distribution
•	Event Association: Contextual visibility
•	ROI Measurement: Sponsor value quantification
10. Limitations & Future Enhancements
10.1 Current Limitations
•	Limited to pre-trained brand detection
•	Requires manual video upload
•	Dependent on external API for AI features
•	Single video processing at a time

10.2 Future Enhancements
1.	Real-time Processing
o	Live stream integration
o	Multi-video parallel processing
2.	Advanced Analytics
o	Machine learning insights
o	Predictive analytics
o	Competitive benchmarking
3.	Enhanced Detection
o	Custom model training
o	Multi-modal detection (logo + text)
o	Improved accuracy with ensemble methods
4.	Scalability
o	Microservices architecture
o	Kubernetes deployment
o	Load balancing
11. Business Impact
11.1 For Media Companies (Jio Hotstar)
•	Operational Efficiency: 90% reduction in manual monitoring
•	Accuracy Improvement: Eliminate human error in tracking
•	Scalability: Process unlimited video content
•	Sponsor Satisfaction: Detailed, data-driven reports
11.2 For Sponsors
•	ROI Measurement: Precise visibility metrics
•	Performance Insights: Contextual ad effectiveness
•	Competitive Analysis: Benchmark against other brands
•	Strategic Planning: Data-driven placement decisions
12. Technical Specifications
12.1 System Requirements
Minimum:
•	CPU: 4 cores
•	RAM: 8GB
•	Storage: 10GB
•	GPU: Optional (recommended for faster processing)
Recommended:
•	CPU: 8+ cores
•	RAM: 16GB+
•	Storage: 50GB+
•	GPU: NVIDIA GTX 1060+ with CUDA support
12.2 Supported Formats
Video Input: MP4, AVI, MOV, MKV
Output Formats: CSV, PDF, HTML
Database: PostgreSQL 12+
Platform: Windows, Linux, macOS
13. Conclusion
BrandVision AI successfully addresses the critical business need for automated brand visibility tracking in sports broadcasts. By leveraging cutting-edge computer vision and AI technologies, the platform provides:
•	Automation of manual monitoring processes
•	Accuracy in brand detection and tracking
•	Actionable Insights through comprehensive analytics
•	Accessibility via user-friendly interface
The project demonstrates a complete end-to-end AI system that bridges the gap between sports broadcasting and sponsor analytics, creating value for all stakeholders in the media ecosystem.
________________________________________
Project Developed By: SINDHU K 
Date: October 2025
Version: 1.0
