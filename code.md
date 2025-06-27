# Sitecore Content Resolver Examples

This document provides concrete code examples for common Content Resolver use cases in Sitecore headless applications.

## Overview

Content Resolvers are essential components that customize how content is serialized and delivered through Sitecore's Layout Service. Below are practical examples for real-world scenarios.

## Example 1: Multi-level Navigation Resolver

**Purpose**: Creates hierarchical navigation structures with multiple levels
**Use Case**: Main site navigation, breadcrumbs, sitemap generation

```csharp
using Sitecore.Data.Items;
using Sitecore.LayoutService.Configuration;
using Sitecore.LayoutService.ItemRendering.ContentsResolvers;
using Sitecore.Mvc.Presentation;
using System.Collections.Generic;
using System.Linq;

namespace YSolution.Foundation.ContentResolvers
{
    public class MultiLevelNavigationResolver : IRenderingContentsResolver
    {
        public object ResolveContents(Rendering rendering, IRenderingConfiguration renderingConfig)
        {
            var contextItem = RenderingContext.Current.ContextItem;
            if (contextItem == null) return null;

            // Get the site root or navigation root
            var navigationRoot = GetNavigationRoot(contextItem);
            if (navigationRoot == null) return null;

            return BuildNavigationTree(navigationRoot, maxDepth: 3);
        }

        private Item GetNavigationRoot(Item contextItem)
        {
            // Find the home page or navigation root
            var homeItem = contextItem.Database.GetItem("/sitecore/content/YSolution/Home");
            return homeItem;
        }

        private object BuildNavigationTree(Item item, int maxDepth, int currentDepth = 0)
        {
            if (currentDepth >= maxDepth) return null;

            var children = item.Children
                .Where(child => child.Paths.IsContentItem && 
                               !child.Name.StartsWith("_") &&
                               child.Fields["ShowInNavigation"]?.Value == "1")
                .Select(child => new
                {
                    Id = child.ID.ToString(),
                    Name = child.DisplayName,
                    Url = child.Fields["NavigationUrl"]?.Value ?? 
                          Sitecore.Links.LinkManager.GetItemUrl(child),
                    Title = child.Fields["NavigationTitle"]?.Value ?? child.DisplayName,
                    Children = BuildNavigationTree(child, maxDepth, currentDepth + 1)
                })
                .Where(nav => nav != null)
                .ToList();

            return new
            {
                Id = item.ID.ToString(),
                Name = item.DisplayName,
                Url = item.Fields["NavigationUrl"]?.Value ?? 
                      Sitecore.Links.LinkManager.GetItemUrl(item),
                Title = item.Fields["NavigationTitle"]?.Value ?? item.DisplayName,
                Children = children.Any() ? children : null,
                Level = currentDepth
            };
        }
    }
}
```

### Configuration
1. Create resolver item in `/sitecore/system/Modules/Layout Service/Rendering Contents Resolvers`
2. Set Type field to: `YSolution.Foundation.ContentResolvers.MultiLevelNavigationResolver, YSolution.Foundation`
3. Assign to your navigation rendering component

### Expected Output
```json
{
  "Id": "110D559F-DEA5-42EA-9C1C-8A5DF7E70EF9",
  "Name": "Home",
  "Url": "/",
  "Title": "Home Page",
  "Children": [
    {
      "Id": "197B5EA5-CB85-4A9C-9B8C-8A5DF7E70EF9",
      "Name": "About",
      "Url": "/about",
      "Title": "About Us",
      "Children": [
        {
          "Id": "298C6FB6-DC96-5BAD-AC2D-9B6EE8F81F0A",
          "Name": "Team",
          "Url": "/about/team",
          "Title": "Our Team",
          "Level": 2
        }
      ],
      "Level": 1
    }
  ],
  "Level": 0
}
```

---

## Example 2: Filtered Content Resolver

**Purpose**: Filters and displays content based on multiple criteria
**Use Case**: Blog listings, news feeds, filtered product lists

```csharp
public class FilteredContentResolver : IRenderingContentsResolver
{
    public object ResolveContents(Rendering rendering, IRenderingConfiguration renderingConfig)
    {
        var datasource = rendering.Item;
        if (datasource == null) return null;

        // Get filter parameters from datasource
        var contentRoot = datasource.Fields["ContentRoot"]?.Value;
        var contentType = datasource.Fields["ContentType"]?.Value;
        var categoryFilter = datasource.Fields["CategoryFilter"]?.Value;
        var maxItems = int.TryParse(datasource.Fields["MaxItems"]?.Value, out var max) ? max : 10;

        if (string.IsNullOrEmpty(contentRoot)) return null;

        var rootItem = datasource.Database.GetItem(contentRoot);
        if (rootItem == null) return null;

        var filteredItems = GetFilteredContent(rootItem, contentType, categoryFilter, maxItems);

        return new
        {
            Title = datasource.Fields["Title"]?.Value,
            Items = filteredItems.Select(item => new
            {
                Id = item.ID.ToString(),
                Title = item.Fields["Title"]?.Value ?? item.DisplayName,
                Summary = item.Fields["Summary"]?.Value,
                Image = GetImageField(item, "Image"),
                Date = GetDateField(item, "Date"),
                Category = item.Fields["Category"]?.Value,
                Url = Sitecore.Links.LinkManager.GetItemUrl(item),
                Author = item.Fields["Author"]?.Value
            }).ToList(),
            TotalCount = filteredItems.Count()
        };
    }

    private IEnumerable<Item> GetFilteredContent(Item rootItem, string contentType, 
        string categoryFilter, int maxItems)
    {
        var query = $"{rootItem.Paths.FullPath}//*[@@templatename='{contentType}']";
        var items = rootItem.Database.SelectItems(query);

        if (items == null) return Enumerable.Empty<Item>();

        var filteredItems = items.AsEnumerable();

        // Apply category filter
        if (!string.IsNullOrEmpty(categoryFilter))
        {
            filteredItems = filteredItems.Where(item => 
                item.Fields["Category"]?.Value?.Contains(categoryFilter) == true);
        }

        // Filter by publish date (only published items)
        filteredItems = filteredItems.Where(item => 
            item.Publishing.PublishDate <= DateTime.Now &&
            (item.Publishing.UnpublishDate == DateTime.MinValue || 
             item.Publishing.UnpublishDate > DateTime.Now));

        // Order by date descending and take max items
        return filteredItems
            .OrderByDescending(item => GetDateField(item, "Date") ?? item.Statistics.Created)
            .Take(maxItems);
    }

    private string GetImageField(Item item, string fieldName)
    {
        var imageField = (Sitecore.Data.Fields.ImageField)item.Fields[fieldName];
        if (imageField?.MediaItem != null)
        {
            return Sitecore.Resources.Media.MediaManager.GetMediaUrl(imageField.MediaItem);
        }
        return null;
    }

    private DateTime? GetDateField(Item item, string fieldName)
    {
        var dateField = (Sitecore.Data.Fields.DateField)item.Fields[fieldName];
        return dateField?.DateTime;
    }
}
```

### Datasource Template Fields
Create a template with these fields for the resolver configuration:
- **ContentRoot** (Droptree): Root folder for content search
- **ContentType** (Droplist): Template name to filter by
- **CategoryFilter** (Droplist): Category to filter content
- **MaxItems** (Single-Line Text): Maximum number of items to return
- **Title** (Single-Line Text): Display title for the content list

### Expected Output
```json
{
  "Title": "Latest Blog Posts",
  "Items": [
    {
      "Id": "398D7FC7-ED96-6CBE-BD3E-AC3EF9F92F1B",
      "Title": "Getting Started with Sitecore Headless",
      "Summary": "Learn the basics of implementing headless solutions...",
      "Image": "/media/blog-post-1.jpg",
      "Date": "2024-03-15T10:30:00Z",
      "Category": "Development",
      "Url": "/blog/getting-started-headless",
      "Author": "John Developer"
    }
  ],
  "TotalCount": 5
}
```

---

## Example 3: Aggregated Data Resolver

**Purpose**: Combines data from multiple sources into a single response
**Use Case**: Dashboard widgets, homepage aggregations, content hubs

```csharp
public class AggregatedDataResolver : IRenderingContentsResolver
{
    public object ResolveContents(Rendering rendering, IRenderingConfiguration renderingConfig)
    {
        var datasource = rendering.Item;
        if (datasource == null) return null;

        return new
        {
            MainContent = GetMainContent(datasource),
            RelatedArticles = GetRelatedArticles(datasource),
            RecentNews = GetRecentNews(datasource),
            PopularContent = GetPopularContent(datasource),
            SocialFeeds = GetSocialFeeds(datasource),
            WeatherWidget = GetWeatherData(datasource)
        };
    }

    private object GetMainContent(Item datasource)
    {
        var mainContentId = datasource.Fields["MainContent"]?.Value;
        if (string.IsNullOrEmpty(mainContentId)) return null;

        var mainContent = datasource.Database.GetItem(mainContentId);
        if (mainContent == null) return null;

        return new
        {
            Id = mainContent.ID.ToString(),
            Title = mainContent.Fields["Title"]?.Value,
            Content = mainContent.Fields["Content"]?.Value,
            Image = GetImageField(mainContent, "HeroImage"),
            Author = mainContent.Fields["Author"]?.Value,
            PublishDate = GetDateField(mainContent, "PublishDate")
        };
    }

    private object GetRelatedArticles(Item datasource)
    {
        var relatedFolder = datasource.Fields["RelatedArticlesFolder"]?.Value;
        if (string.IsNullOrEmpty(relatedFolder)) return null;

        var folder = datasource.Database.GetItem(relatedFolder);
        if (folder == null) return null;

        var articles = folder.GetChildren()
            .Where(child => child.TemplateName == "Article")
            .Take(3)
            .Select(article => new
            {
                Id = article.ID.ToString(),
                Title = article.Fields["Title"]?.Value,
                Summary = article.Fields["Summary"]?.Value,
                Url = Sitecore.Links.LinkManager.GetItemUrl(article),
                Thumbnail = GetImageField(article, "Thumbnail")
            });

        return articles.ToList();
    }

    private object GetRecentNews(Item datasource)
    {
        var newsRoot = datasource.Database.GetItem("/sitecore/content/YSolution/News");
        if (newsRoot == null) return null;

        var recentNews = newsRoot.Axes.GetDescendants()
            .Where(item => item.TemplateName == "News Article")
            .Where(item => GetDateField(item, "PublishDate") >= DateTime.Now.AddDays(-30))
            .OrderByDescending(item => GetDateField(item, "PublishDate"))
            .Take(5)
            .Select(news => new
            {
                Id = news.ID.ToString(),
                Headline = news.Fields["Headline"]?.Value,
                Summary = news.Fields["Summary"]?.Value,
                PublishDate = GetDateField(news, "PublishDate"),
                Category = news.Fields["Category"]?.Value,
                Url = Sitecore.Links.LinkManager.GetItemUrl(news)
            });

        return recentNews.ToList();
    }

    private object GetPopularContent(Item datasource)
    {
        // This would typically integrate with analytics data
        var popularRoot = datasource.Database.GetItem("/sitecore/content/YSolution/Popular");
        if (popularRoot == null) return null;

        var popularItems = popularRoot.GetChildren()
            .Take(4)
            .Select(item => new
            {
                Id = item.ID.ToString(),
                Title = item.Fields["Title"]?.Value ?? item.DisplayName,
                ViewCount = item.Fields["ViewCount"]?.Value ?? "0",
                Thumbnail = GetImageField(item, "Thumbnail"),
                Url = Sitecore.Links.LinkManager.GetItemUrl(item)
            });

        return popularItems.ToList();
    }

    private object GetSocialFeeds(Item datasource)
    {
        var socialRoot = datasource.Fields["SocialFeedsFolder"]?.Value;
        if (string.IsNullOrEmpty(socialRoot)) return null;

        var socialFolder = datasource.Database.GetItem(socialRoot);
        if (socialFolder == null) return null;

        var socialFeeds = socialFolder.GetChildren()
            .Select(feed => new
            {
                Platform = feed.Fields["Platform"]?.Value,
                Username = feed.Fields["Username"]?.Value,
                FeedUrl = feed.Fields["FeedUrl"]?.Value,
                DisplayCount = feed.Fields["DisplayCount"]?.Value ?? "5"
            });

        return socialFeeds.ToList();
    }

    private object GetWeatherData(Item datasource)
    {
        var showWeather = datasource.Fields["ShowWeather"]?.Value == "1";
        if (!showWeather) return null;

        return new
        {
            Location = datasource.Fields["WeatherLocation"]?.Value ?? "New York",
            ApiKey = datasource.Fields["WeatherApiKey"]?.Value,
            Units = datasource.Fields["WeatherUnits"]?.Value ?? "metric",
            ShowForecast = datasource.Fields["ShowForecast"]?.Value == "1"
        };
    }

    // Helper methods
    private string GetImageField(Item item, string fieldName)
    {
        var imageField = (Sitecore.Data.Fields.ImageField)item.Fields[fieldName];
        if (imageField?.MediaItem != null)
        {
            return Sitecore.Resources.Media.MediaManager.GetMediaUrl(imageField.MediaItem);
        }
        return null;
    }

    private DateTime? GetDateField(Item item, string fieldName)
    {
        var dateField = (Sitecore.Data.Fields.DateField)item.Fields[fieldName];
        return dateField?.DateTime;
    }
}
```

### Expected Output
```json
{
  "MainContent": {
    "Id": "499E8FC8-FE97-7DCF-CE4F-BD4FF0F93G2C",
    "Title": "Welcome to Our Platform",
    "Content": "<p>Discover amazing content...</p>",
    "Image": "/media/hero-image.jpg",
    "Author": "Content Team",
    "PublishDate": "2024-03-20T14:30:00Z"
  },
  "RelatedArticles": [
    {
      "Id": "5AAF9GD9-GF98-8EDE-DF5G-CE5GG1G94H3D",
      "Title": "Related Article 1",
      "Summary": "Brief summary...",
      "Url": "/articles/related-1",
      "Thumbnail": "/media/thumb-1.jpg"
    }
  ],
  "RecentNews": [
    {
      "Id": "6BBG0HE0-HG09-9FEF-EG6H-DF6HH2H05I4E",
      "Headline": "Breaking News Today",
      "Summary": "Important update...",
      "PublishDate": "2024-03-22T09:15:00Z",
      "Category": "Technology",
      "Url": "/news/breaking-today"
    }
  ],
  "PopularContent": [...],
  "SocialFeeds": [...],
  "WeatherWidget": {...}
}
```

---

## Example 4: Product Catalog Resolver

**Purpose**: E-commerce product listings with advanced filtering
**Use Case**: Product category pages, search results, product recommendations

```csharp
public class ProductCatalogResolver : IRenderingContentsResolver
{
    public object ResolveContents(Rendering rendering, IRenderingConfiguration renderingConfig)
    {
        var datasource = rendering.Item;
        if (datasource == null) return null;

        var categoryId = datasource.Fields["ProductCategory"]?.Value;
        var maxProducts = int.TryParse(datasource.Fields["MaxProducts"]?.Value, out var max) ? max : 12;
        var sortBy = datasource.Fields["SortBy"]?.Value ?? "Name";
        var showOutOfStock = datasource.Fields["ShowOutOfStock"]?.Value == "1";

        if (string.IsNullOrEmpty(categoryId)) return null;

        var category = datasource.Database.GetItem(categoryId);
        if (category == null) return null;

        var products = GetProductsFromCategory(category, maxProducts, sortBy, showOutOfStock);

        return new
        {
            CategoryName = category.DisplayName,
            CategoryDescription = category.Fields["Description"]?.Value,
            TotalProducts = products.Count(),
            Products = products.Select(product => new
            {
                Id = product.ID.ToString(),
                Name = product.Fields["ProductName"]?.Value ?? product.DisplayName,
                SKU = product.Fields["SKU"]?.Value,
                Price = decimal.TryParse(product.Fields["Price"]?.Value, out var price) ? price : 0,
                SalePrice = decimal.TryParse(product.Fields["SalePrice"]?.Value, out var salePrice) ? salePrice : (decimal?)null,
                Description = product.Fields["ShortDescription"]?.Value,
                MainImage = GetImageField(product, "MainImage"),
                Gallery = GetImageGallery(product),
                InStock = product.Fields["InStock"]?.Value == "1",
                StockQuantity = int.TryParse(product.Fields["StockQuantity"]?.Value, out var stock) ? stock : 0,
                Rating = decimal.TryParse(product.Fields["AverageRating"]?.Value, out var rating) ? rating : 0,
                ReviewCount = int.TryParse(product.Fields["ReviewCount"]?.Value, out var reviews) ? reviews : 0,
                Categories = GetProductCategories(product),
                Tags = GetProductTags(product),
                Url = Sitecore.Links.LinkManager.GetItemUrl(product)
            }).ToList(),
            Filters = GetAvailableFilters(category)
        };
    }

    private IEnumerable<Item> GetProductsFromCategory(Item category, int maxProducts, 
        string sortBy, bool showOutOfStock)
    {
        var products = category.Axes.GetDescendants()
            .Where(item => item.TemplateName == "Product");

        if (!showOutOfStock)
        {
            products = products.Where(p => p.Fields["InStock"]?.Value == "1");
        }

        // Apply sorting
        switch (sortBy.ToLower())
        {
            case "price":
                products = products.OrderBy(p => decimal.TryParse(p.Fields["Price"]?.Value, out var price) ? price : 0);
                break;
            case "name":
                products = products.OrderBy(p => p.DisplayName);
                break;
            case "newest":
                products = products.OrderByDescending(p => p.Statistics.Created);
                break;
            case "rating":
                products = products.OrderByDescending(p => decimal.TryParse(p.Fields["AverageRating"]?.Value, out var rating) ? rating : 0);
                break;
            default:
                products = products.OrderBy(p => p.DisplayName);
                break;
        }

        return products.Take(maxProducts);
    }

    private List<string> GetImageGallery(Item product)
    {
        var galleryField = product.Fields["ImageGallery"];
        if (galleryField == null || string.IsNullOrEmpty(galleryField.Value)) return new List<string>();

        var imageIds = galleryField.Value.Split('|');
        var imageUrls = new List<string>();

        foreach (var imageId in imageIds)
        {
            if (ID.TryParse(imageId, out var id))
            {
                var imageItem = product.Database.GetItem(id);
                if (imageItem != null)
                {
                    imageUrls.Add(Sitecore.Resources.Media.MediaManager.GetMediaUrl(imageItem));
                }
            }
        }

        return imageUrls;
    }

    private List<string> GetProductCategories(Item product)
    {
        var categoriesField = product.Fields["Categories"];
        if (categoriesField == null || string.IsNullOrEmpty(categoriesField.Value)) return new List<string>();

        var categoryIds = categoriesField.Value.Split('|');
        var categories = new List<string>();

        foreach (var categoryId in categoryIds)
        {
            if (ID.TryParse(categoryId, out var id))
            {
                var categoryItem = product.Database.GetItem(id);
                if (categoryItem != null)
                {
                    categories.Add(categoryItem.DisplayName);
                }
            }
        }

        return categories;
    }

    private List<string> GetProductTags(Item product)
    {
        var tagsField = product.Fields["Tags"]?.Value;
        if (string.IsNullOrEmpty(tagsField)) return new List<string>();

        return tagsField.Split(',').Select(tag => tag.Trim()).ToList();
    }

    private object GetAvailableFilters(Item category)
    {
        var products = category.Axes.GetDescendants()
            .Where(item => item.TemplateName == "Product");

        var priceRanges = products
            .Select(p => decimal.TryParse(p.Fields["Price"]?.Value, out var price) ? price : 0)
            .Where(price => price > 0);

        var brands = products
            .Select(p => p.Fields["Brand"]?.Value)
            .Where(brand => !string.IsNullOrEmpty(brand))
            .Distinct();

        return new
        {
            PriceRange = new
            {
                Min = priceRanges.Any() ? priceRanges.Min() : 0,
                Max = priceRanges.Any() ? priceRanges.Max() : 0
            },
            Brands = brands.ToList(),
            InStockOnly = true
        };
    }

    private string GetImageField(Item item, string fieldName)
    {
        var imageField = (Sitecore.Data.Fields.ImageField)item.Fields[fieldName];
        if (imageField?.MediaItem != null)
        {
            return Sitecore.Resources.Media.MediaManager.GetMediaUrl(imageField.MediaItem);
        }
        return null;
    }
}
```

### Expected Output
```json
{
  "CategoryName": "Electronics",
  "CategoryDescription": "Latest electronic devices and accessories",
  "TotalProducts": 8,
  "Products": [
    {
      "Id": "7CCH1IF1-IH10-0GFG-FH7I-EG7II3I16J5F",
      "Name": "Wireless Headphones Pro",
      "SKU": "WHP-001",
      "Price": 299.99,
      "SalePrice": 249.99,
      "Description": "Premium wireless headphones with noise cancellation",
      "MainImage": "/media/headphones-main.jpg",
      "Gallery": ["/media/headphones-1.jpg", "/media/headphones-2.jpg"],
      "InStock": true,
      "StockQuantity": 15,
      "Rating": 4.5,
      "ReviewCount": 42,
      "Categories": ["Electronics", "Audio"],
      "Tags": ["wireless", "bluetooth", "premium"],
      "Url": "/products/wireless-headphones-pro"
    }
  ],
  "Filters": {
    "PriceRange": {
      "Min": 49.99,
      "Max": 999.99
    },
    "Brands": ["Apple", "Sony", "Bose"],
    "InStockOnly": true
  }
}
```

---

## Key Features Demonstrated

### **Data Aggregation**
- Combining multiple content sources
- Related content suggestions  
- Cross-referencing different item types

### **Filtering & Sorting**
- Dynamic query building using Sitecore Fast Query
- Date-based filtering with publish/unpublish dates
- Category and tag-based filtering
- Multiple sorting options (price, name, date, rating)

### **Performance Optimization**
- Efficient queries using `SelectItems()` and LINQ
- Lazy loading of related data
- Configurable item limits to prevent large result sets
- Caching considerations for frequently accessed data

### **Rich Content Support**
- Image field handling with proper URL generation
- Media URL generation for headless consumption
- Multi-list field parsing for galleries and categories
- Date field processing with proper DateTime handling
- Complex field types (TreelistEx, Multilist, etc.)

## Configuration Best Practices

### 1. **Resolver Registration**
```xml
<!-- In your config file -->
<configuration xmlns:patch="http://www.sitecore.net/xmlconfig/">
  <sitecore>
    <services>
      <register serviceType="Sitecore.LayoutService.ItemRendering.ContentsResolvers.IRenderingContentsResolver, Sitecore.LayoutService"
                implementationType="YSolution.Foundation.ContentResolvers.MultiLevelNavigationResolver, YSolution.Foundation"
                lifetime="Singleton" />
    </services>
  </sitecore>
</configuration>
```

### 2. **Datasource Templates**
Create specific templates for each resolver's configuration needs:
- **Navigation Resolver Template**: MaxDepth, ShowHidden, NavigationRoot
- **Content Filter Template**: ContentRoot, ContentType, CategoryFilter, MaxItems
- **Product Catalog Template**: ProductCategory, MaxProducts, SortBy, ShowOutOfStock

### 3. **Error Handling**
```csharp
public object ResolveContents(Rendering rendering, IRenderingConfiguration renderingConfig)
{
    try
    {
        var datasource = rendering.Item;
        if (datasource == null)
        {
            Sitecore.Diagnostics.Log.Warn("ContentResolver: No datasource item found", this);
            return null;
        }

        // Resolver logic here
        return result;
    }
    catch (Exception ex)
    {
        Sitecore.Diagnostics.Log.Error("ContentResolver execution failed", ex, this);
        return new { Error = "Content temporarily unavailable" };
    }
}
```

Each resolver is designed to be configurable through Sitecore items, allowing content editors to control behavior without requiring code changes. They also include proper error handling, logging, and null-checking for production environments.