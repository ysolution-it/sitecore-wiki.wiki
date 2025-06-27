using Sitecore.Data.Items;
using Sitecore.LayoutService.Configuration;
using Sitecore.LayoutService.ItemRendering.ContentsResolvers;
using Sitecore.Mvc.Presentation;
using System.Collections.Generic;
using System.Linq;
using Sitecore.Data;
using Sitecore.Context;
using System;

namespace YSolution.Foundation.ContentResolvers
{
    // Example 1: Multi-level Navigation Resolver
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

    // Example 2: Filtered Content List Resolver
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

    // Example 3: Aggregated Data Resolver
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
            // For demonstration, we'll use a simple approach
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
            // This would typically integrate with social media APIs
            // For demonstration, we'll return configured social links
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
            // This would typically integrate with weather APIs
            // For demonstration, we'll return configured weather settings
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

    // Example 4: Product Catalog Resolver (E-commerce scenario)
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

            // Parse multi-list field for image IDs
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
}