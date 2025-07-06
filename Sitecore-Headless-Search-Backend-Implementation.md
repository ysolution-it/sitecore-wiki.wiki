# Sitecore Headless Search Backend Implementation

## Overview
This document outlines the implementation of a comprehensive search backend for a Sitecore headless portal. The solution covers multiple search approaches including Sitecore Search, Solr, and custom GraphQL implementations.

## Architecture Overview

### Search Components
1. **Search Index** - Solr or Sitecore Search
2. **Search API** - GraphQL/REST endpoints
3. **Search Service** - Business logic layer
4. **Content Indexing** - Automated content crawling and indexing

## Implementation Options

### Option 1: Sitecore Search (Recommended)

#### 1. Configuration

```csharp
// App_Config/Include/SearchConfig.config
<configuration xmlns:patch="http://www.sitecore.net/xmlconfig/">
  <sitecore>
    <contentSearch>
      <configuration type="Sitecore.ContentSearch.ContentSearchConfiguration, Sitecore.ContentSearch">
        <indexes hint="list:AddIndex">
          <index id="portal_search_index" type="Sitecore.ContentSearch.SolrProvider.SolrSearchIndex, Sitecore.ContentSearch.SolrProvider">
            <param desc="name">$(id)</param>
            <param desc="core">portal_search_core</param>
            <param desc="propertyStore" ref="contentSearch/indexConfigurations/databasePropertyStore" param1="$(id)" />
            <configuration ref="contentSearch/indexConfigurations/defaultSolrIndexConfiguration" />
            <strategies hint="list:AddStrategy">
              <strategy ref="contentSearch/indexing/strategies/synchronousStrategy" />
            </strategies>
            <locations hint="list:AddCrawler">
              <crawler type="Sitecore.ContentSearch.SitecoreItemCrawler, Sitecore.ContentSearch">
                <Database>web</Database>
                <Root>/sitecore/content/Portal</Root>
              </crawler>
            </locations>
          </index>
        </indexes>
      </configuration>
    </contentSearch>
  </sitecore>
</configuration>
```

#### 2. Search Service Implementation

```csharp
using Sitecore.ContentSearch;
using Sitecore.ContentSearch.Linq;
using Sitecore.ContentSearch.SearchTypes;
using System.Collections.Generic;
using System.Linq;

public class PortalSearchService
{
    private readonly string _indexName = "portal_search_index";
    
    public SearchResults<SearchResultItem> SearchContent(SearchQuery query)
    {
        using (var context = ContentSearchManager.GetIndex(_indexName).CreateSearchContext())
        {
            var searchQuery = context.GetQueryable<SearchResultItem>();
            
            // Apply search filters
            if (!string.IsNullOrEmpty(query.Query))
            {
                searchQuery = searchQuery.Where(item => 
                    item.Content.Contains(query.Query) || 
                    item.Name.Contains(query.Query) ||
                    item["title"].Contains(query.Query));
            }
            
            // Apply content type filters
            if (query.ContentTypes?.Any() == true)
            {
                searchQuery = searchQuery.Where(item => 
                    query.ContentTypes.Contains(item.TemplateName));
            }
            
            // Apply date filters
            if (query.StartDate.HasValue)
            {
                searchQuery = searchQuery.Where(item => 
                    item.CreatedDate >= query.StartDate.Value);
            }
            
            if (query.EndDate.HasValue)
            {
                searchQuery = searchQuery.Where(item => 
                    item.CreatedDate <= query.EndDate.Value);
            }
            
            // Apply pagination
            var totalResults = searchQuery.Count();
            var results = searchQuery
                .Skip((query.Page - 1) * query.PageSize)
                .Take(query.PageSize)
                .ToList();
            
            return new SearchResults<SearchResultItem>
            {
                Results = results,
                TotalResults = totalResults,
                Page = query.Page,
                PageSize = query.PageSize,
                TotalPages = (int)Math.Ceiling((double)totalResults / query.PageSize)
            };
        }
    }
    
    public Dictionary<string, int> GetFacets(string query)
    {
        using (var context = ContentSearchManager.GetIndex(_indexName).CreateSearchContext())
        {
            var searchQuery = context.GetQueryable<SearchResultItem>();
            
            if (!string.IsNullOrEmpty(query))
            {
                searchQuery = searchQuery.Where(item => 
                    item.Content.Contains(query) || 
                    item.Name.Contains(query));
            }
            
            return searchQuery
                .GroupBy(item => item.TemplateName)
                .ToDictionary(g => g.Key, g => g.Count());
        }
    }
}
```

#### 3. Search Models

```csharp
public class SearchQuery
{
    public string Query { get; set; }
    public List<string> ContentTypes { get; set; } = new List<string>();
    public DateTime? StartDate { get; set; }
    public DateTime? EndDate { get; set; }
    public int Page { get; set; } = 1;
    public int PageSize { get; set; } = 10;
    public string SortBy { get; set; } = "relevance";
    public bool SortDescending { get; set; } = true;
    public List<string> Tags { get; set; } = new List<string>();
}

public class SearchResults<T>
{
    public List<T> Results { get; set; }
    public int TotalResults { get; set; }
    public int Page { get; set; }
    public int PageSize { get; set; }
    public int TotalPages { get; set; }
    public Dictionary<string, int> Facets { get; set; }
}

public class SearchResultItem : Sitecore.ContentSearch.SearchTypes.SearchResultItem
{
    [IndexField("title")]
    public string Title { get; set; }
    
    [IndexField("content")]
    public string Content { get; set; }
    
    [IndexField("summary")]
    public string Summary { get; set; }
    
    [IndexField("tags")]
    public List<string> Tags { get; set; }
    
    [IndexField("author")]
    public string Author { get; set; }
    
    [IndexField("category")]
    public string Category { get; set; }
    
    [IndexField("published_date")]
    public DateTime PublishedDate { get; set; }
}
```

### Option 2: GraphQL Search API

#### 1. GraphQL Schema

```csharp
public class SearchSchema : Schema
{
    public SearchSchema(IServiceProvider serviceProvider) : base(serviceProvider)
    {
        Query = serviceProvider.GetRequiredService<SearchQuery>();
    }
}

public class SearchQuery : ObjectGraphType
{
    public SearchQuery(PortalSearchService searchService)
    {
        Field<SearchResultsType>("search")
            .Argument<StringGraphType>("query")
            .Argument<ListGraphType<StringGraphType>>("contentTypes")
            .Argument<DateTimeGraphType>("startDate")
            .Argument<DateTimeGraphType>("endDate")
            .Argument<IntGraphType>("page")
            .Argument<IntGraphType>("pageSize")
            .Argument<StringGraphType>("sortBy")
            .Argument<BooleanGraphType>("sortDescending")
            .Resolve(context =>
            {
                var searchQuery = new SearchQuery
                {
                    Query = context.GetArgument<string>("query"),
                    ContentTypes = context.GetArgument<List<string>>("contentTypes") ?? new List<string>(),
                    StartDate = context.GetArgument<DateTime?>("startDate"),
                    EndDate = context.GetArgument<DateTime?>("endDate"),
                    Page = context.GetArgument<int>("page", 1),
                    PageSize = context.GetArgument<int>("pageSize", 10),
                    SortBy = context.GetArgument<string>("sortBy", "relevance"),
                    SortDescending = context.GetArgument<bool>("sortDescending", true)
                };
                
                return searchService.SearchContent(searchQuery);
            });
            
        Field<ListGraphType<FacetType>>("facets")
            .Argument<StringGraphType>("query")
            .Resolve(context =>
            {
                var query = context.GetArgument<string>("query");
                return searchService.GetFacets(query)
                    .Select(f => new Facet { Name = f.Key, Count = f.Value });
            });
    }
}
```

#### 2. GraphQL Types

```csharp
public class SearchResultsType : ObjectGraphType<SearchResults<SearchResultItem>>
{
    public SearchResultsType()
    {
        Field<ListGraphType<SearchResultItemType>>("results");
        Field<IntGraphType>("totalResults");
        Field<IntGraphType>("page");
        Field<IntGraphType>("pageSize");
        Field<IntGraphType>("totalPages");
        Field<ListGraphType<FacetType>>("facets");
    }
}

public class SearchResultItemType : ObjectGraphType<SearchResultItem>
{
    public SearchResultItemType()
    {
        Field<StringGraphType>("id");
        Field<StringGraphType>("title");
        Field<StringGraphType>("content");
        Field<StringGraphType>("summary");
        Field<StringGraphType>("url");
        Field<StringGraphType>("templateName");
        Field<ListGraphType<StringGraphType>>("tags");
        Field<StringGraphType>("author");
        Field<StringGraphType>("category");
        Field<DateTimeGraphType>("publishedDate");
        Field<DateTimeGraphType>("createdDate");
        Field<DateTimeGraphType>("updatedDate");
    }
}

public class FacetType : ObjectGraphType<Facet>
{
    public FacetType()
    {
        Field<StringGraphType>("name");
        Field<IntGraphType>("count");
    }
}
```

### Option 3: REST API Implementation

#### 1. Search Controller

```csharp
[ApiController]
[Route("api/[controller]")]
public class SearchController : ControllerBase
{
    private readonly PortalSearchService _searchService;
    
    public SearchController(PortalSearchService searchService)
    {
        _searchService = searchService;
    }
    
    [HttpGet]
    public async Task<ActionResult<SearchResults<SearchResultItem>>> Search([FromQuery] SearchQuery query)
    {
        try
        {
            var results = _searchService.SearchContent(query);
            return Ok(results);
        }
        catch (Exception ex)
        {
            return StatusCode(500, new { error = ex.Message });
        }
    }
    
    [HttpGet("facets")]
    public async Task<ActionResult<Dictionary<string, int>>> GetFacets([FromQuery] string query)
    {
        try
        {
            var facets = _searchService.GetFacets(query);
            return Ok(facets);
        }
        catch (Exception ex)
        {
            return StatusCode(500, new { error = ex.Message });
        }
    }
    
    [HttpGet("suggestions")]
    public async Task<ActionResult<List<string>>> GetSuggestions([FromQuery] string query)
    {
        try
        {
            var suggestions = _searchService.GetSuggestions(query);
            return Ok(suggestions);
        }
        catch (Exception ex)
        {
            return StatusCode(500, new { error = ex.Message });
        }
    }
}
```

## Advanced Features

### 1. Auto-Complete and Suggestions

```csharp
public class SearchSuggestionsService
{
    private readonly string _indexName = "portal_search_index";
    
    public List<string> GetSuggestions(string query, int maxSuggestions = 10)
    {
        using (var context = ContentSearchManager.GetIndex(_indexName).CreateSearchContext())
        {
            var searchQuery = context.GetQueryable<SearchResultItem>();
            
            // Get suggestions from titles
            var titleSuggestions = searchQuery
                .Where(item => item.Title.StartsWith(query))
                .Select(item => item.Title)
                .Take(maxSuggestions / 2)
                .ToList();
            
            // Get suggestions from content
            var contentSuggestions = searchQuery
                .Where(item => item.Content.Contains(query))
                .Select(item => item.Title)
                .Take(maxSuggestions / 2)
                .ToList();
            
            return titleSuggestions.Union(contentSuggestions).ToList();
        }
    }
}
```

### 2. Search Analytics

```csharp
public class SearchAnalyticsService
{
    private readonly ILogger<SearchAnalyticsService> _logger;
    
    public SearchAnalyticsService(ILogger<SearchAnalyticsService> logger)
    {
        _logger = logger;
    }
    
    public void LogSearchQuery(SearchQuery query, int resultCount, long executionTime)
    {
        var analyticsData = new
        {
            Query = query.Query,
            ContentTypes = query.ContentTypes,
            ResultCount = resultCount,
            ExecutionTime = executionTime,
            Timestamp = DateTime.UtcNow,
            Page = query.Page,
            PageSize = query.PageSize
        };
        
        _logger.LogInformation("Search Query: {SearchAnalytics}", 
            JsonSerializer.Serialize(analyticsData));
    }
    
    public Dictionary<string, int> GetTopSearchQueries(int days = 30)
    {
        // Implementation would depend on your logging/analytics storage
        // This is a placeholder for the concept
        return new Dictionary<string, int>();
    }
}
```

### 3. Search Result Caching

```csharp
public class CachedSearchService
{
    private readonly PortalSearchService _searchService;
    private readonly IMemoryCache _cache;
    private readonly TimeSpan _cacheExpiration = TimeSpan.FromMinutes(15);
    
    public CachedSearchService(PortalSearchService searchService, IMemoryCache cache)
    {
        _searchService = searchService;
        _cache = cache;
    }
    
    public SearchResults<SearchResultItem> SearchContent(SearchQuery query)
    {
        var cacheKey = GenerateCacheKey(query);
        
        if (_cache.TryGetValue(cacheKey, out SearchResults<SearchResultItem> cachedResults))
        {
            return cachedResults;
        }
        
        var results = _searchService.SearchContent(query);
        
        _cache.Set(cacheKey, results, _cacheExpiration);
        
        return results;
    }
    
    private string GenerateCacheKey(SearchQuery query)
    {
        return $"search_{query.Query}_{string.Join(",", query.ContentTypes)}_{query.Page}_{query.PageSize}_{query.SortBy}";
    }
}
```

## Deployment and Configuration

### 1. Dependency Injection Setup

```csharp
public void ConfigureServices(IServiceCollection services)
{
    // Register search services
    services.AddScoped<PortalSearchService>();
    services.AddScoped<SearchSuggestionsService>();
    services.AddScoped<SearchAnalyticsService>();
    services.AddScoped<CachedSearchService>();
    
    // Add memory cache for search results
    services.AddMemoryCache();
    
    // Configure GraphQL
    services.AddGraphQL(builder =>
    {
        builder.AddSchema<SearchSchema>();
        builder.AddSystemTextJson();
    });
}
```

### 2. Index Rebuilding Strategy

```csharp
public class SearchIndexManager
{
    private readonly string _indexName = "portal_search_index";
    
    public async Task RebuildIndex()
    {
        var index = ContentSearchManager.GetIndex(_indexName);
        
        // Full rebuild
        await Task.Run(() => index.Rebuild());
    }
    
    public async Task UpdateIndex(Item item)
    {
        var index = ContentSearchManager.GetIndex(_indexName);
        
        // Incremental update
        await Task.Run(() => index.Update(item));
    }
    
    public void ScheduleIndexRebuild()
    {
        // Schedule daily index rebuild at 2 AM
        var timer = new System.Threading.Timer(async _ =>
        {
            await RebuildIndex();
        }, null, TimeSpan.Zero, TimeSpan.FromDays(1));
    }
}
```

## Performance Optimization

### 1. Search Query Optimization

```csharp
public class OptimizedSearchService : PortalSearchService
{
    public override SearchResults<SearchResultItem> SearchContent(SearchQuery query)
    {
        using (var context = ContentSearchManager.GetIndex(_indexName).CreateSearchContext())
        {
            var searchQuery = context.GetQueryable<SearchResultItem>();
            
            // Use boost for title matches
            if (!string.IsNullOrEmpty(query.Query))
            {
                searchQuery = searchQuery.Where(item => 
                    item.Title.Contains(query.Query).Boost(2.0f) ||
                    item.Content.Contains(query.Query));
            }
            
            // Optimize field selection
            var results = searchQuery
                .Select(item => new SearchResultItem
                {
                    ItemId = item.ItemId,
                    Title = item.Title,
                    Content = item.Content,
                    Url = item.Url,
                    TemplateName = item.TemplateName,
                    CreatedDate = item.CreatedDate
                })
                .Skip((query.Page - 1) * query.PageSize)
                .Take(query.PageSize)
                .ToList();
            
            return new SearchResults<SearchResultItem>
            {
                Results = results,
                TotalResults = searchQuery.Count(),
                Page = query.Page,
                PageSize = query.PageSize
            };
        }
    }
}
```

### 2. Monitoring and Health Checks

```csharp
public class SearchHealthCheck : IHealthCheck
{
    private readonly string _indexName = "portal_search_index";
    
    public Task<HealthCheckResult> CheckHealthAsync(HealthCheckContext context, CancellationToken cancellationToken = default)
    {
        try
        {
            var index = ContentSearchManager.GetIndex(_indexName);
            
            using (var searchContext = index.CreateSearchContext())
            {
                var testQuery = searchContext.GetQueryable<SearchResultItem>().Take(1).ToList();
                
                return Task.FromResult(HealthCheckResult.Healthy("Search index is operational"));
            }
        }
        catch (Exception ex)
        {
            return Task.FromResult(HealthCheckResult.Unhealthy($"Search index error: {ex.Message}"));
        }
    }
}
```

## API Documentation

### GraphQL Query Examples

```graphql
# Basic search query
query {
  search(query: "technology", page: 1, pageSize: 10) {
    results {
      id
      title
      summary
      url
      publishedDate
    }
    totalResults
    totalPages
  }
}

# Advanced search with filters
query {
  search(
    query: "innovation"
    contentTypes: ["Article", "BlogPost"]
    startDate: "2024-01-01"
    page: 1
    pageSize: 20
    sortBy: "publishedDate"
    sortDescending: true
  ) {
    results {
      title
      content
      author
      category
      tags
    }
    facets {
      name
      count
    }
  }
}

# Get search facets
query {
  facets(query: "technology") {
    name
    count
  }
}
```

### REST API Examples

```bash
# Basic search
GET /api/search?query=technology&page=1&pageSize=10

# Advanced search
GET /api/search?query=innovation&contentTypes=Article,BlogPost&startDate=2024-01-01&page=1&pageSize=20&sortBy=publishedDate&sortDescending=true

# Get facets
GET /api/search/facets?query=technology

# Get suggestions
GET /api/search/suggestions?query=tech
```

## Testing

### Unit Tests

```csharp
[TestClass]
public class PortalSearchServiceTests
{
    private PortalSearchService _searchService;
    
    [TestInitialize]
    public void Setup()
    {
        _searchService = new PortalSearchService();
    }
    
    [TestMethod]
    public void SearchContent_WithValidQuery_ReturnsResults()
    {
        // Arrange
        var query = new SearchQuery { Query = "test", Page = 1, PageSize = 10 };
        
        // Act
        var results = _searchService.SearchContent(query);
        
        // Assert
        Assert.IsNotNull(results);
        Assert.IsTrue(results.Results.Count <= 10);
    }
    
    [TestMethod]
    public void SearchContent_WithFilters_ReturnsFilteredResults()
    {
        // Arrange
        var query = new SearchQuery 
        { 
            Query = "test", 
            ContentTypes = new List<string> { "Article" },
            Page = 1, 
            PageSize = 10 
        };
        
        // Act
        var results = _searchService.SearchContent(query);
        
        // Assert
        Assert.IsNotNull(results);
        Assert.IsTrue(results.Results.All(r => r.TemplateName == "Article"));
    }
}
```

## Deployment Checklist

1. **Index Configuration**
   - [ ] Search index is properly configured
   - [ ] Index rebuild scheduled
   - [ ] Field mappings are correct

2. **API Endpoints**
   - [ ] GraphQL schema is published
   - [ ] REST endpoints are accessible
   - [ ] Authentication is configured

3. **Performance**
   - [ ] Caching is enabled
   - [ ] Index optimization is configured
   - [ ] Monitoring is set up

4. **Security**
   - [ ] Input validation is implemented
   - [ ] Rate limiting is configured
   - [ ] CORS policy is set

5. **Testing**
   - [ ] Unit tests pass
   - [ ] Integration tests pass
   - [ ] Performance tests completed

This comprehensive backend search implementation provides a robust foundation for your Sitecore headless portal search functionality with multiple API options, advanced features, and production-ready optimizations.