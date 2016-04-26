## Comparison of Web and Desktop development

### Web
| Aspect | Pros  | Cons  |
|-----|---|---|
| Future proofing    | It can be foreseen that the browser will be with us for a long time. Strong effort by browser vendors to improve speed and features  | You need to keep current with all the changes  |
| Multi-platform    | No platform or OS-specific concerns, One deployment to linux should suffice | Cross-browser support is a concern though we have a limited environment and tools to hide the differences |
| Device support    | Can support tablets/mobile/etc  |  |
| Security    | More or less established security patterns  | Web servers get probed all the time for flaws, need to consider security at all times.  |
| UI | Many choices for UI toolkits to produce useful html/css. Lot of available documentation/blogs/etc | It could be difficult for non web developers to take, especially aspects like css or dom tree manipulation. It is an evolving landscape |
| Front end Programming | Tons of UI frameworks, libraries supporting UI widgets, and lots of documentation and examples | Javascript has many flaws and debugging can be difficult. This is mitigated by our use of scala.js |
| Backend Programming | Not very different form what's required for desktop apps |  |
| Deployment | No need to build for different platforms | Testing for multiple browsers required |