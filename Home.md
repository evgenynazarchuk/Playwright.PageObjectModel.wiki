Welcome to the PlaywrightPageObjectModel wiki!

# Installation

Create a test project and add the Playwright dependency.

Run commands:

`dotnet new nunit -n PlaywrightTests`

`cd PlaywrightTests`

`dotnet add package Playwright.Synchronous --version 1.17.0.7`

`dotnet add package Playwright.FluentAssertions --version 1.17.0.11`

`dotnet add package Playwright.PageObjectModel --version 1.17.0.8`

`dotnet add package Microsoft.Playwright.NUnit --version 1.17.2`

`playwright install`

# First test project

Create folder Models for configuration of block and page models

Create file UIBlock.cs

```csharp
using Microsoft.Playwright;
using Playwright.PageObjectModel;

namespace BingPageObjectModel.Models;

public class UIBlock<TPageModel> : BlockModel<TPageModel>
    where TPageModel : PageModel
{
    // default constructor
    public UIBlock(TPageModel pageModel, string selector, PageQuerySelectorOptions? options = null)
        : base(pageModel, selector, options) { }

    // default constructor
    public UIBlock(BlockModel<TPageModel> parentBlockModel, string selector)
        : base(parentBlockModel, selector) { }
}
```

Create file UIPage.cs

```csharp
using Microsoft.Playwright;
using Playwright.PageObjectModel;
using Playwright.Synchronous;

namespace BingPageObjectModel.Models;

public class UIPage : PageModel
{
    // default constructor
    public UIPage(IPage page)
        : base(page) { }

    public override void WaitForLoadPage()
    {
        Page.WaitForLoadState(LoadState.Load);
        //Page.WaitForLoadState(LoadState.DOMContentLoaded);
        //Page.WaitForLoadState(LoadState.NetworkIdle);
    }
}
```

Create folder Blocks for description blocks of pages

Add file SearchBar.cs
Add class SearchBar with two default constructors

```csharp
using BingPageObjectModel.Models;
using BingPageObjectModel.Pages;
using Microsoft.Playwright;
using Playwright.PageObjectModel;

namespace BingPageObjectModel.Blocks;

public class SearchBar<TPageModel> : UIBlock<TPageModel>
    where TPageModel : PageModel
{
    // default constructor
    public SearchBar(TPageModel pageModel, string selector, PageQuerySelectorOptions? options = null)
        : base(pageModel, selector, options) { }

    // default constructor
    public SearchBar(BlockModel<TPageModel> parentBlockModel, string selector)
        : base(parentBlockModel, selector) { }

    // get text from search input bar
    public string SearchText => this.InputValue("input#sb_form_q");

    // return new page
    public ResultPage SearchByText(string searchText)
    {
        ClearInput("input");
        Type("input", searchText);
        Press("Enter", "input");
        return new ResultPage(this.PageModel.Page);
    }
}
```

Add file SearchResult.cs
Add class SearchResult with two default constructors

```csharp
using BingPageObjectModel.Models;
using Microsoft.Playwright;
using Playwright.PageObjectModel;

namespace BingPageObjectModel.Blocks;

public class SearchResult<TPageModel> : UIBlock<TPageModel>
    where TPageModel : PageModel
{
    // default constructor
    public SearchResult(TPageModel pageModel, string selector, PageQuerySelectorOptions? options = null)
        : base(pageModel, selector, options) { }

    // default constructor
    public SearchResult(BlockModel<TPageModel> parentBlockModel, string selector)
        : base(parentBlockModel, selector) { }

    // get text from label
    public string ResultCount => this.TextContent("span.sb_count");
}
```

Create folder Pages for pages description

Create file MainPage.cs
Add class MainPage with the default constructor

```csharp
using BingPageObjectModel.Blocks;
using BingPageObjectModel.Models;
using Microsoft.Playwright;

namespace BingPageObjectModel.Pages;

public class MainPage : UIPage
{
    // default constructor
    public MainPage(IPage page)
        : base(page) { }

    // add search bar for main page
    public SearchBar<MainPage> SearchBar => new(this, "form#sb_form");
}

```

Create file ResultPage.cs
Add class ResultPage with the default constructor

```csharp
using BingPageObjectModel.Blocks;
using BingPageObjectModel.Models;
using Microsoft.Playwright;

namespace BingPageObjectModel.Pages;

public class ResultPage : UIPage
{
    // default constructor
    public ResultPage(IPage page)
        : base(page) { }

    // add block models for result page
    public SearchBar<ResultPage> SearchBar => new(this, "form#sb_form");

    public SearchResult<ResultPage> SearchResult => new(this, "div#b_tween");
}
```

Create folder Support

Create file BingTest.cs

Create class BingTest for the open main page

```csharp
using BingPageObjectModel.Pages;
using Microsoft.Playwright.NUnit;
using Playwright.Synchronous;

namespace BingSearchTests.NUnit.Support;

public class BingTest : ContextTest
{
    public MainPage OpenMainPage()
    {
        //Desktop Chrome
        //Galaxy S5
        var options = Playwright.Devices["Desktop Chrome"];
        options.Locale = "en-US";

        var context = this.NewContext(options).GetAwaiter().GetResult();
        var page = context.NewPage();

        page.Goto("https://bing.com");

        return new MainPage(page);
    }
}
```

Create folder Tests

Create file Tests.cs

```csharp
using BingSearchTests.NUnit.Support;
using NUnit.Framework;
using Playwright.FluentAssertions;

namespace BingSearchTests;

public class Tests : BingTest
{
    // assert for page model
    [Test]
    public void Test1()
    {
        OpenMainPage().Should().HaveTitle("Bing");
    }

    // assert for block model
    // parameterized test
    [Test]
    [TestCase("playwright")]
    [TestCase("windows 11")]
    public void Test2(string searchText)
    {
        OpenMainPage()
            .SearchBar
            .SearchByText($"{searchText}")
            .Should().HaveTitle($"{searchText} - Bing")
            .SearchBar
            .SearchByText($"{searchText}")
            .Should().HaveTitle($"{searchText} - Bing");
    }

    // assert primitive types
    [Test]
    public void Test3()
    {
        OpenMainPage()
            .SearchBar.SearchByText("playwright")
            .SearchResult.VerifyThat(block =>
            {
                block.ResultCount.Should().Be("4 310 000 results");
                // other tests for primitive types
            })
            .UpToPage()
            .SearchBar.VerifyThat(block => block.SearchText.Should().Be("playwright"));
    }
}
```

Sample test project 
https://github.com/evgenynazarchuk/Playwright.PageObjectModel/tree/master/Tests/BingSearchTests.NUnit