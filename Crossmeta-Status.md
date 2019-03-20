# Status
Release 2.0.1 includes EV code signed drivers for all windows platforms. Recommend using Windows Server 2016 or the equivalent Windows 10 (**build 14393**) for full functionality of Busybox. However on all versions Crossmeta kernel is expected to work properly.

| Windows Family | Build Number | Crossmeta Core | BusyBox | WSL |
| --- | --- | --- | --- | --- |
| Windows 2008 R2 | SP1 | Verified &#x1F49A;| ash shell limited due to lack of kernel mode console | Not Available |
| Windows Server 2012 | R2 Build 9600 | Verified &#x1F49A; | busybox ash works but console has no termio support | Not Available |
| Windows Server 2016 | Version	10.0.14393 <br> Build 14393 | Verified &#x1F49A; | Works &#x1F49A; |  Not visible as drvfs limits to NTFS |
| Windows Server 2019 | Version	1809 Build 17763.379 | Verified &#x1F49A; | shell broken due to fork bug | Works with minor problems |