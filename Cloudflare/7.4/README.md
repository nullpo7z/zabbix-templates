# **Cloudflare Status by JSON**

## **Overview**

This is a Zabbix template for monitoring the service status of Cloudflare components using the official Statuspage.io API.  
It utilizes the standard Zabbix HTTP Agent, so no external scripts (such as Python or Shell scripts) are required.

## **Features**

* **No External Scripts**: Uses the native Zabbix HTTP Agent.  
* **Low-Level Discovery (LLD)**: Automatically detects all Cloudflare components (API, Dashboard, PoPs in various regions, etc.).  
* **Filtering**: Allows filtering of monitoring targets (e.g., specific countries or regions) using macros.  
* **Outage Detection**: Detects status changes and triggers alerts for:  
  * Degraded Performance  
  * Partial Outage  
  * Major Outage  
  * Under Maintenance

## **Requirements**

* Zabbix 7.4 or higher

## **Setup**

1. Import template\_cloud\_cloudflare\_status.yaml via the Zabbix Web Interface.  
2. Apply the template to the target host.  
3. Configure the macros if necessary (see below).

## **Configuration**

### **Macros**

This template uses the following user macros:

| Macro | Description | Default |
| :---- | :---- | :---- |
| {$CLOUDFLARE.COUNTRY} | A regular expression to filter monitoring targets by country or city name. Since Cloudflare has a vast number of components, use this to monitor only specific regions (e.g., Tokyo, Osaka). Leave empty or set to . to monitor everything. | (Empty) |

**Configuration Examples:**

* To monitor only Tokyo and Osaka PoPs: (Tokyo|Osaka)  
* To monitor only components in Japan: Japan

## **Items**

### **Master Item**

| Name | Key | Description |
| :---- | :---- | :---- |
| Cloudflare \- Get Status JSON | cloudflare.status.get | Retrieves the current status information in JSON format from https://www.cloudflarestatus.com/api/v2/summary.json. |

### **Discovery Rules**

| Name | Key | Description |
| :---- | :---- | :---- |
| Cloudflare Components Discovery | cloudflare.components.discovery | Extracts component information from the JSON to create items and triggers. Grouping elements are excluded. |

### **Triggers**

Triggers are created with the following severities based on the status:

* **Information**: Under maintenance  
* **Warning**: Performance degraded  
* **High**: Partial outage  
* **Disaster**: Major outage

---

## **Important Notes**

* **Item Count Warning**: Cloudflare's Statuspage contains hundreds of components (including PoPs in cities worldwide). Applying this template without configuring the {$CLOUDFLARE.COUNTRY} macro may result in the creation of a large number of items. It is highly recommended to filter for specific regions or functions relevant to your infrastructure.
