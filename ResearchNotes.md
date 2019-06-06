* FileCart
* UI: AvaloniaUI
* ReactiveUI under that - https://github.com/reactiveui/reactiveui
* Rx.NET under that? https://github.com/dotnet/reactive
* File copy: I don't see a single updating file copy that looks good; not a good idea to use streams
* I can launch an async file copy, then also launch a file watcher
* Maybe wrap that up in a library that provides an INotifyPropertyChanged wrapper because I don't want to create an INotifyPropertyChanged wrapper property in my ViewModel for every Model element that I want to display in my View.
* [[TestingResearch]]