Before releasing your GLE hack, you will need to ensure that you complete the release checklist.<br/>While some items are specific to GLE, others are good for you to do even for vanilla mods.

# Release Checklist
- Make sure your hack works for [all 5 regions of SMG2](#region-support)
- Make sure any additional code works for all 5 regions of SMG2
- Do not include any unmodified SMG2 files
- Have your hack translated into [all 12 Languages](#Languages), or [remap languages](#Language-Remap-Example) you don't have onto languages you do have.
- **Make sure your hack runs on console through to 100% completion**
- If you have AllCompleteMessage enabled, make sure the message successfully gets sent to the Wii Message Board

Here are some optional suggestions.
- Check all custom music for Copyright

## Region Support
Some regions are not supported in certain versions of GLE.<br/>
Make sure your hack runs on all of the regions that the GLE version you're using supports<br/>
The following SMG2 regions are supported:
| Banner | Title | GameID | GLE Version |
| :---: | --- | --- | :--: |
| ![USA](_Resources/images/Banner/USA.png) | Super Mario Galaxy 2 | SB4E01 | GLE-V1+ |
| ![EUR](_Resources/images/Banner/EUR.png) | Super Mario Galaxy 2 | SB4P01 | GLE-V2+ |
| ![JPN](_Resources/images/Banner/JPN.png) | スーパーマリオギャラクシー 2 | SB4J01 | GLE-V2+ |
| ![KOR](_Resources/images/Banner/KOR.png) | 슈퍼 마리오 Wii 2 | SB4K01 | GLE-V3+ |
| ![TAW](_Resources/images/Banner/TAW.png) | スーパーマリオギャラクシー 2 | SB4W01 | GLE-V3+ |

## Languages
Super Mario Galaxy 2 has **12 Localizations**.<br/>
***If it is not possible to get a translation for each, you should make sure you remap the other languages to a language you do have.***
| Language | LocalizeData Folder Name | Region |
| --- | --- | --- |
| American/Canadian English | UsEnglish | NTSC-U |
| Canadian French | UsFrench | NTSC-U |
| Mexican Spanish | UsSpanish | NTSC-U |
| British English | EuEnglish | PAL |
| French of France | EuFrench | PAL |
| Spanish | EuSpanish | PAL |
| German | EuGerman | PAL |
| Dutch* | EuDutch | PAL |
| Italian | EuItalian | PAL |
| Japanese | JpJapanese | NTSC-J |
| Korean | KrKorean | NTSC-K |
| Chinese | AsTradChinese | NTSC-W |

> *Note: In vanilla SMG2, EuDutch just contained the same content that EuEnglish did.*

### Language Remap Example
Below is an example Riivolution patch that will remap British English over Dutch.
```xml
<folder external="LocalizeData/EuEnglish" disc="/LocalizeData/EuDutch" create="true"/>
```