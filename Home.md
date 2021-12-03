Welcome to the PlaywrightPageObjectModel wiki!

# Installation

Create a test project and add the Playwright dependency.

Run commands:

`dotnet new nunit -n PlaywrightTests`

`cd PlaywrightTests`

`dotnet add package Microsoft.Playwright.NUnit --version 1.17.2`

`dotnet add package Playwright.PageObjectModel --version 1.17.0.8`

`playwright install`

# First test project

Create base folder Models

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

Create folder Blocks

Add file SearchBar.cs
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

Create folder Pages

Create file MainPage.cs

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