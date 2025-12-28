
# Prefiltered URLs for Sports Page Display

## Overview
This guide explains how to construct URLs with prefiltered parameters for displaying sports pages with specific sport and gender filters.

## URL Structure

### Base Format
```
https://<domain>.<extension>/Display/ShowSportsPage?ContainerID=<id>&IsCompany=<boolean>&gender=<gender>&sport=<sport>
```

### Example
```
https://example-domain.ca/Display/ShowSportsPage?ContainerID=1234456789&IsCompany=False&gender=Male&sport=Soccer
```

## URL Components

### 1. Base URL (Required)
```
https://example-domain.ca/Display/ShowSportsPage?
```
- This portion references the page to load
- **Must always remain the same**
- **Must end with `?`** for parameters to work correctly

### 2. Container Identification (Required)

| Parameter | Description | Values |
|-----------|-------------|---------|
| `ContainerID` | The company or channel identifier | Numeric ID (e.g., `1234456789`) |
| `IsCompany` | Specifies container type | `True` = Company<br>`False` = Channel |

**Examples:**
- Company: `ContainerID=987654321&IsCompany=True`
- Channel: `ContainerID=1234456789&IsCompany=False`

### 3. Filter Parameters

| Parameter | Description | Accepted Values | Notes |
|-----------|-------------|-----------------|-------|
| `gender` | Gender filter | `Male` or `Female` | Case-sensitive |
| `sport` | Sport filter | Any valid sport name | Must match exact spelling and capitalization |

## Complete URL Examples

### Channel with Male Soccer Filter
```
https://example-domain.ca/Display/ShowSportsPage?ContainerID=1234456789&IsCompany=False&gender=Male&sport=Soccer
```

### Company with Female Basketball Filter
```
https://example-domain.ca/Display/ShowSportsPage?ContainerID=987654321&IsCompany=True&gender=Female&sport=Basketball
```

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Filters not applying | Ensure the URL ends with `?` before parameters |
| Gender filter not working | Check capitalization (`Male`/`Female` not `male`/`female`) |
| Sport filter not working | Verify exact spelling and capitalization of sport name |
| Page not loading | Confirm `ContainerID` is valid and `IsCompany` matches the ID type |

