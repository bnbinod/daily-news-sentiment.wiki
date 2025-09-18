# API Endpoints

GET /api/stats
Returns system statistics
```json
{
  "total_articles": 3107,
  "latest_update": "2025-09-12T00:00:00",
  "average_title_score": -0.044
}
```
## GET /api/sentiment-data
Returns raw sentiment data

## POST /api/fetch-news
Triggers manual news processing
