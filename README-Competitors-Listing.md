# Competitor Analysis Workflow

## Overview
This n8n workflow automates comprehensive competitor analysis by identifying a company's top 3 competitors and gathering detailed business intelligence on each competitor, including social media presence, financial data, and operational information.

## Workflow Description
**File:** `Competitiors listing.json`

The workflow takes a company name as input and produces a detailed analysis of its main competitors, storing the results in a PostgreSQL database for further analysis and reporting.

## Features
- 🏢 **Company Input**: Web form interface for entering company names
- 🔍 **AI-Powered Competitor Discovery**: Uses Google Gemini to identify top 3 competitors
- 📊 **Comprehensive Data Collection**: Gathers 12+ data points per competitor
- 📱 **Social Media Analysis**: Tracks presence across all major platforms
- 💾 **Database Storage**: Automatically stores results in PostgreSQL
- 🤖 **Fully Automated**: End-to-end processing with minimal human intervention
- 🔒 **Secure Template**: No sensitive credentials included - ready for repository sharing

## Workflow Architecture

### Node Structure
1. **Company Name Input** (`formTrigger`)
   - Web form for company name entry
   - Example placeholder: "Coca-Cola"

2. **Find Top 3 Competitors** (`langchain.agent`)
   - AI-powered competitor identification
   - Returns structured JSON with competitor names

3. **Get Competitor Info** (`langchain.agent`)
   - Deep-dive analysis for each competitor
   - Retrieves comprehensive business data

4. **Split Competitors** (`code`)
   - Transforms bulk data into individual records
   - Prepares data for database insertion

5. **Insert rows in table** (`postgres`)
   - Stores competitor data in database
   - Table: `competitor_details`

### AI Models Used
- **Google Gemini Chat Model**: Powers both competitor discovery and data gathering

## Data Collection Points

For each competitor, the workflow collects:

| Field | Description |
|-------|-------------|
| **Name** | Official company name |
| **Net Worth** | Latest valuation with source attribution |
| **Instagram** | Official Instagram profile URL |
| **Facebook** | Official Facebook profile URL |
| **X/Twitter** | Official X/Twitter profile URL |
| **LinkedIn** | Official LinkedIn profile URL |
| **YouTube** | Official YouTube channel URL |
| **Social Media Followers** | Follower counts for each platform |
| **Area of Operation** | Geographic regions/countries |
| **Company Website** | Official website URL |
| **Brand Information** | 2-3 sentence business summary |

## Database Schema

The workflow inserts data into the `competitor_details` table with the following structure:

```sql
CREATE TABLE competitor_details (
    id SERIAL PRIMARY KEY,
    source_company VARCHAR,
    competitor_name VARCHAR NOT NULL,
    net_worth VARCHAR,
    instagram_url VARCHAR,
    facebook_url VARCHAR,
    twitter_url VARCHAR,
    linkedin_url VARCHAR,
    youtube_url VARCHAR,
    social_media_followers VARCHAR,
    area_of_operation VARCHAR,
    company_website VARCHAR,
    brand_information VARCHAR,
    retrieved_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Prerequisites

### Required Credentials
1. **Google Gemini API Key**
   - Create credential in n8n with type: "Google PaLM API"
   - Name it appropriately (e.g., "Google Gemini API Key")
   - Used for AI-powered competitor analysis

2. **PostgreSQL Database**
   - Set up database connection in n8n
   - Name it appropriately (e.g., "Competitor Analysis DB")
   - Ensure `competitor_details` table exists (see schema above)

### Required n8n Packages
- `@n8n/n8n-nodes-langchain` - For AI agent functionality
- `n8n-nodes-base` - Core n8n nodes

## Setup Instructions

### 1. Import Workflow
```bash
# Import the workflow file into your n8n instance
# File: Competitiors listing.json
```

### 2. Configure Credentials
After importing, you'll need to set up the following credentials:

#### Google Gemini API Credentials
1. Go to n8n Settings > Credentials
2. Create new credential of type "Google PaLM API" 
3. Add your Google Gemini API key
4. Name it (e.g., "Google Gemini API Key")
5. Connect it to both "Google Gemini Chat Model2" and "Google Gemini Chat Model3" nodes

#### PostgreSQL Database Credentials  
1. Go to n8n Settings > Credentials
2. Create new credential of type "Postgres"
3. Enter your database connection details
4. Name it (e.g., "Competitor Analysis DB")  
5. Connect it to the "Insert rows in a table" node

### 3. Database Setup



### 3. Database Setup
```sql
-- Create the required table
CREATE TABLE IF NOT EXISTS competitor_details (
    id SERIAL PRIMARY KEY,
    source_company VARCHAR(255),
    competitor_name VARCHAR(255) NOT NULL,
    net_worth TEXT,
    instagram_url VARCHAR(500),
    facebook_url VARCHAR(500),
    twitter_url VARCHAR(500),
    linkedin_url VARCHAR(500),
    youtube_url VARCHAR(500),
    social_media_followers TEXT,
    area_of_operation TEXT,
    company_website VARCHAR(500),
    brand_information TEXT,
    retrieved_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 4. Activate Workflow
- Enable the workflow in n8n
- Test with a sample company name
- Verify database connections are working

## Usage

### Running the Analysis
1. Navigate to the workflow webhook URL (generated automatically when workflow is activated)
2. Enter a company name (e.g., "Tesla", "Kalyan Jewellers", "Microsoft")
3. Submit the form
4. Wait for processing (typically 1.5 - 3 minutes)
5. Check database for results

### Example Input/Output

**Input:**
```
Company Name: "Kalyan Jewellers"
```

**Output (Database Records):**
```json
[
  {
    "id": 16,
    "source_company": "Kalyan Jewellers",
    "competitor_name": "Titan Company (Tanishq)",
    "net_worth": "Approximately $39.5 billion USD (Market Capitalization as of June 2024)",
    "instagram_url": "https://www.instagram.com/tanishqjewellery/",
    "facebook_url": "https://www.facebook.com/Tanishq/",
    "twitter_url": "https://twitter.com/TanishqJewelry",
    "linkedin_url": "https://www.linkedin.com/company/titan-company-limited/",
    "youtube_url": "https://www.youtube.com/@TanishqJewellery",
    "social_media_followers": "{\"Instagram\":\"2.5M+\",\"Facebook\":\"3.4M+\",\"X/Twitter\":\"135K+\",\"LinkedIn\":\"1.4M+ (Titan Company)\",\"YouTube\":\"850K+\"}",
    "area_of_operation": "{India,\"United Arab Emirates\",\"United States\"}",
    "company_website": "https://www.tanishq.co.in/",
    "brand_information": "Tanishq, a flagship jewellery brand of Titan Company Limited (part of the Tata Group), offers a wide range of gold, diamond, and platinum jewellery. It targets discerning Indian consumers seeking certified purity, contemporary, and traditional designs with a strong emphasis on trust and craftsmanship. Tanishq is renowned for its transparent policies and extensive retail presence, establishing itself as a leader in India's organized jewellery market.",
    "retrieved_at": "2025-08-05T06:14:16.905Z"
  },
  {
    "id": 17,
    "source_company": "Kalyan Jewellers",
    "competitor_name": "Malabar Gold & Diamonds",
    "net_worth": "Approximately $6.8 billion USD (Estimated IPO Valuation as of early 2024)",
    "instagram_url": "https://www.instagram.com/malabargoldanddiamonds/",
    "facebook_url": "https://www.facebook.com/malabargoldanddiamonds",
    "twitter_url": "https://twitter.com/malabartweets",
    "linkedin_url": "https://www.linkedin.com/company/malabar-gold-and-diamonds/",
    "youtube_url": "https://www.youtube.com/@MalabarGoldandDiamondsOfficial",
    "social_media_followers": "{\"Instagram\":\"2.8M+\",\"Facebook\":\"7.6M+\",\"X/Twitter\":\"29K+\",\"LinkedIn\":\"600K+\",\"YouTube\":\"1.2M+\"}",
    "area_of_operation": "{India,\"United Arab Emirates\",Qatar,Kuwait,Bahrain,Oman,\"Kingdom of Saudi Arabia\",Singapore,Malaysia,\"United States\",\"United Kingdom\",Canada,Australia}",
    "company_website": "https://www.malabargoldanddiamonds.com/",
    "brand_information": "Malabar Gold & Diamonds is a global jewellery retailer with a strong presence across Asia, the Middle East, and Western markets. It caters to a diverse customer base, offering a vast collection of gold, diamond, and precious stone jewellery, often incorporating traditional and contemporary designs. The brand is known for its 'Malabar Promise' emphasizing transparent pricing, responsible sourcing, and customer service.",
    "retrieved_at": "2025-08-05T06:14:16.905Z"
  },
  {
    "id": 18,
    "source_company": "Kalyan Jewellers",
    "competitor_name": "Joyalukkas",
    "net_worth": "Approximately $4.6 billion USD (Estimated IPO Valuation as of March 2023)",
    "instagram_url": "https://www.instagram.com/joyalukkas/",
    "facebook_url": "https://www.facebook.com/Joyalukkas",
    "twitter_url": "https://twitter.com/joyalukkas",
    "linkedin_url": "https://www.linkedin.com/company/joyalukkas/",
    "youtube_url": "https://www.youtube.com/@JoyalukkasOfficial",
    "social_media_followers": "{\"Instagram\":\"1.4M+\",\"Facebook\":\"3.8M+\",\"X/Twitter\":\"25K+\",\"LinkedIn\":\"270K+\",\"YouTube\":\"450K+\"}",
    "area_of_operation": "{India,\"United Arab Emirates\",\"Kingdom of Saudi Arabia\",Bahrain,Kuwait,Qatar,Oman,\"United Kingdom\",\"United States\",Singapore,Malaysia}",
    "company_website": "https://www.joyalukkas.com/",
    "brand_information": "Joyalukkas is an international jewellery group with an extensive retail network specializing in gold, diamond, and precious stone jewellery. It targets a broad global demographic, offering a blend of traditional craftsmanship and modern designs. The brand's unique selling proposition lies in its vast product range, commitment to customer satisfaction, and a reputation for trust and quality established over decades of operation.",
    "retrieved_at": "2025-08-05T06:14:16.905Z"
  }
]
```


## Workflow Tags
- **N8N Course** - Educational workflow
- **Social Media Analysis** - Social platform tracking
- **Creator Hub** - Content creation tools
- **Competitor Analysis** - Business intelligence

## Performance Notes
- **Processing Time**: 1.5-3 minutes per company
- **API Calls**: ~6-10 calls to Google Gemini per execution
- **Data Accuracy**: Dependent on AI model knowledge cutoff
- **Rate Limits**: Respect Google Gemini API limits

## Troubleshooting

### Common Issues
1. **AI Response Format**: Workflow includes JSON cleaning logic
2. **API Rate Limits**: Add delays if hitting Gemini limits
3. **Database Errors**: Verify table schema and permissions
4. **Empty Results**: Check AI prompts and model responses

### Error Handling
- JSON parsing errors are handled in the Split Competitors node
- Database connection failures will stop execution
- Invalid company names may return empty competitor lists
- Credential errors will prevent workflow execution

## Customization Options

### Modify Data Points
Edit the "Get Competitor Info" prompt to add/remove data fields:
```javascript
// In the prompt, add new requirements like:
// * **Market Cap**: Current market capitalization
// * **Founded**: Year company was established
```

### Change Competitor Count
Modify the "Find Top 3 Competitors" prompt:
```javascript
// Change "top 3 competitors" to "top 5 competitors"
```

### Database Customization
Add new columns to the PostgreSQL table and update the mapping in the database node.

### Alternative AI Models
You can substitute the Google Gemini models for other AI models by:
1. Replacing the model nodes with your preferred AI provider
2. Updating the credential configuration
3. Ensuring the prompts are compatible with your chosen model