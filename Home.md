Welcome to the 3Pseller wiki!

Amazon 3P Seller Data
Amazon 3P Seller Data script is written in Python 3, which extracts 3P seller information based on its ASIN.

Fields
Below are the fields that can be extracted using the script:

    Seller Name 
    Price 
    Rating of Seller 
    Product Condition 
    Delivery Options
    Product Shipping
    Positive Percentage


Install Packages
Before running this script please install the following packages:

    Python Requests
    LXML
    UnicodeCSV


Running The Script

    Example 1:

Suppose we wish to extract information for Portal Mini Black from Amazon.com.

The ASIN for Portal Mini Black in the USA is B07XKWKQYT.and the country code for Amazon.com is the USA.

python3 amazon-data ASIN country_code 

python3 amazon-list "B07XKWKQYT" "usa"

    Example 2:

Suppose we wish to extract information for Portal 10'' White from Amazon.ca.

The ASIN for Portal 10'' White in Canada is B07Y11FM6X.and the country code for Amazon.ca is ca.

python3 amazon-data ASIN country_code 

python3 amazon-list "B07Y11FM6X" "ca"

Result:

The script will return a CSV file with the scraped data.

Please Note: 

    Please update the user agent on Line 15 of the script: P133752449 with the latest one before running the script otherwise it can return you incomplete results. The list of different user agents for the Chrome browser is provided in the attached link: https://www.whatismybrowser.com/guides/the-latest-user-agent/chrome. 
    I was using the Chrome browser on Mac OS to scrape data.