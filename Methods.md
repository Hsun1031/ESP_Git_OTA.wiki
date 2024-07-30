## 🎉init GithubReleaseOTA Object

### ✨`GithubReleaseOTA(const char* username, const char* repository)` Initialize GithubReleaseOTA object with public repository

- `Parameters`:
  - `username` - `const char*`: GitHub username
  - `repository` - `const char*`: GitHub repository

### ✨`GithubReleaseOTA(const char* username, const char* repository, const char* token)` Initialize GithubReleaseOTA object with private repository

- `Parameters`:
  - `username` - `const char*`: GitHub username
  - `repository` - `const char*`: GitHub repository
  - `token` - `const char*`: GitHub token

### 🚨`token` hint

Token need `Contents` repository permissions (read), see Github API: [Get a release asset](https://docs.github.com/en/rest/releases/assets?apiVersion=2022-11-28#get-a-release-asset)

## 🔒️Setup CA Certificate

### ✨`void setCACert(const char* ca)` Set website CA (Certificate Authority)

- `Parameters`:
  - `ca` - `const char*`: Certificate Authority

example:

```cpp
const char* PEM_CA_CERT = \
    "-----BEGIN CERTIFICATE-----\n" \
    ...
    ...
    "-----END CERTIFICATE-----\n";

ota.setCACert(PEM_CA_CERT);
```

## 🏷️Get Tag

### ✨`String getLatestRelease()` Get Latest release tag

- `Returns`:
  - `String`: Latest release

### ✨`std::vector<String> getReleaseTagList()` Get all release tags

- `Returns`:
  - `std::vector<String>`: List of release tags

example:

```cpp
std::vector<String> tags = ota.getReleaseTagList()
for (String tag : tags) {
    Serial.println(tag);
}
```

## 🔖Get Release ([`GithubRelease`](https://github.com/Hsun1031/ESP_Git_OTA/wiki/Object/#githubrelease) Object)

### ✨`GithubRelease getLatestRelease()` Get Latest release

- `Returns`:
  - [`GithubRelease`](https://github.com/Hsun1031/ESP_Git_OTA/wiki/Object/#githubrelease): Latest release

### ✨`GithubRelease getReleaseByTagName(const char* tagName)` Get release by tag name

- `Parameters`:
  - `tagName` - `const char*`: Tag name
- `Returns`:
  - [`GithubRelease`](https://github.com/Hsun1031/ESP_Git_OTA/wiki/Object/#githubrelease): Release

## 📦️Get Asset ([`GithubReleaseAsset`](https://github.com/Hsun1031/ESP_Git_OTA/wiki/Object/#githubreleaseasset) Object)

### ✨`GithubReleaseAsset getAssetByname(GithubRelease release, const char* name)` Get asset by asset name

- `Parameters`:
  - `release` - [`GithubRelease`](https://github.com/Hsun1031/ESP_Git_OTA/wiki/Object/#githubrelease): Release
  - `name` - `const char*`: Asset name
- `Returns`:
  - [`GithubReleaseAsset`](https://github.com/Hsun1031/ESP_Git_OTA/wiki/Object/#githubreleaseasset): Asset

## ⚡️Flash Firmware or SPIFFS

To Flash Firmware or SPIFFS, Use on `Loop` function

- Returns `int`:
  - `0`: Success
  - `1`: Null URL
  - `2`: Connect error
  - `3`: Begin error
  - `4`: Write error
  - `5`: End error

### ✨`int flashFirmware(GithubReleaseAsset asset);` Flash firmware by asset

- `Parameters`:
  - `asset` - [`GithubReleaseAsset`](https://github.com/Hsun1031/ESP_Git_OTA/wiki/Object/#githubreleaseasset): Asset

### ✨`int flashFirmware(GithubRelease release, const char* name)` Flash firmware by release and asset name

- `Parameters`:
  - `release` - [`GithubRelease`](https://github.com/Hsun1031/ESP_Git_OTA/wiki/Object/#githubrelease): Release
  - `name` - `const char*`: Asset name

### ✨`int flashSpiffs(GithubReleaseAsset asset)` Flash SPIFFS by asset

- `Parameters`:
  - `asset` - [`GithubReleaseAsset`](https://github.com/Hsun1031/ESP_Git_OTA/wiki/Object/#githubreleaseasset): Asset

### ✨`int flashSpiffs(GithubRelease release, const char* name)` Flash SPIFFS by release and asset name

- `Parameters`:
  - `release` - [`GithubRelease`](https://github.com/Hsun1031/ESP_Git_OTA/wiki/Object/#githubrelease): Release
  - `name` - `const char*`: Asset name

### ✨`int GithubReleaseOTA::flashByAssetId(int assetId, int flashType)` Flash by asset id

- `Parameters`:
  - `assetId` - `int`: Asset id
  - `flashType` - `int`: Flash type (`Firmware`: U_FLASH, `SPIFFS`: U_SPIFFS)

## ♻️Free Memory

- ✨`void freeRelease(GithubRelease& release)` Free release object
- ✨`void freeReleaseAsset(GithubReleaseAsset& asset)` Free asset object
- ✨`void freeAuthor(GithubAuthor& author)` Free author object
