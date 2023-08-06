# IP lab Assignment 3
## 1. Let’s begin our exploration of HTTP by downloading a very simple HTML file - one that is very short and contains no embedded objects. Do the following:

i. Start up your web browser.

ii. Start the Wireshark packet sniffer, as described in the Introductory lab (but don’t yet begin packet capture). Enter “http” (just the letters, not the quotation marks) in the display-filter-specification window, so that only captured HTTP messages will be displayed later in the packet-listing window. (We’re only interested in the HTTP protocol here, and don’t want to see the clutter of all captured packets).

iii. Wait more than one minute (we’ll see why shortly), and then begin Wireshark packet capture.

iv. Enter the following into your browser
http://gaia.cs.umass.edu/wireshark-labs/HTTP-wireshark-file1.html
Your browser should display a very simple, one-line HTML file.

v. Stop Wireshark packet capture.

![a](https://github.com/gobi098/IPLabAssignment/assets/43345588/cee190a4-d350-4cce-a835-a8e5e2652596)


## By looking at the information in the HTTP GET and response messages, answer the following questions.

### 1.Is your browser running HTTP version 1.0 or 1.1? What version of HTTP is the server running?

![1](https://github.com/gobi098/IPLabAssignment/assets/43345588/7db8ba7e-6c72-42ae-97d9-a11987cdc488)

>Both the browser and server is running in version 1.1

### 2. What languages (if any) do your browser indicate that it can accept to the server? 

![2](https://github.com/gobi098/IPLabAssignment/assets/43345588/9bbb4812-5b90-456a-adfb-4a0ef304b723)

>The language accept by browser is english both US and UK.


### 3. What is the IP address of your computer? Of the gaia.cs.umass.edu server?

![3](https://github.com/gobi098/IPLabAssignment/assets/43345588/842646e8-c126-4e13-ae11-9fa248ea2dca)

>System IP address:10.11.139.215
>Destination IP address:128.119.245.12


### 4. What is the status code returned from the server to your browser?

![4](https://github.com/gobi098/IPLabAssignment/assets/43345588/914be0b8-fee7-4a3f-9b83-34611b2f9f50)

>The status code returned from the server to the browser is HTTP/1.1 200 OK\


### 5. When was the HTML file that you are retrieving last modified at the server?

![5](https://github.com/gobi098/IPLabAssignment/assets/43345588/73ce3bc3-021d-4e09-a9d5-578f85abdfbe)


>The HTML file that are retrieved last modified at the server is Last-Modified: Sun, 06 Aug 2023 05:35:02 GMT\r\n

### 6. How many bytes of content are being returned to your browser?

![6](https://github.com/gobi098/IPLabAssignment/assets/43345588/79bee5bb-9d21-4b1e-85c2-1f0dbcba074d)

>The Content length is 128. (File Data:128 bytes).

### 7. By inspecting the raw data in the packet content window, do you see any headers within the data that are not displayed in the packet-listing window? If so, name one.

![7](https://github.com/gobi098/IPLabAssignment/assets/43345588/97d60dc0-e158-498d-bff1-ac9ba86bae64)


>Since the Line Based Text Data showing the exact content as on the website, there is no encryption on the website.


***


## 2. Before performing the steps below, ensure your browser’s cache is empty.

i.Start up your web browser, and make sure your browser’s cache is cleared, as discussed above.

ii.Start up the Wireshark packet sniffer

iii.Enter the following URL into your browser http://gaia.cs.umass.edu/wireshark-labs/HTTP-wireshark-file2.html Your browser should display a very simple five-line HTML file.

iv.Quickly enter the same URL into your browser again (or simply select the refresh button on your browser).

v.Stop Wireshark packet capture and enter “http” in the display-filter-specification window, so that only captured HTTP messages will be displayed later in the packet-listing window.

![b](https://github.com/gobi098/IPLabAssignment/assets/43345588/b2acf506-2b16-4263-8d6b-eb807064fd18)


## Answer the following questions:

### 8. Inspect the contents of the first HTTP GET request from your browser to the server. Do you see an “IF-MODIFIED-SINCE” line in the HTTP GET?

![9](https://github.com/gobi098/IPLabAssignment/assets/43345588/30525f4b-ac8c-4edc-b5b2-efd99eba7e78)


>IF-MODIFIED-SINCE line is not present in the first HTTP GET request from browser to the server.

### 9. Inspect the contents of the server response. Did the server explicitly return the contents of the file? How can you tell?


![8](https://github.com/gobi098/IPLabAssignment/assets/43345588/44c987ab-2b13-4ad5-b013-07ebc745b260)


>Server is explicitly returning the contents of the file that can be viewed in Line-based text data: text/html (10 lines)


### 10. Now inspect the contents of the second HTTP GET request from your browser to the server. Do you see an “IF-MODIFIED-SINCE:” line in the HTTP GET? What information follows the “IF-MODIFIED-SINCE:” header?


![10](https://github.com/gobi098/IPLabAssignment/assets/43345588/55802b29-229b-43cf-9b64-c03bca91047b)

>IF-MODIFIED-SINCE line is present, If-Modified-Since: Sun, 06 Aug 2023 05:59:02 GMT\r\n

### 11. What is the HTTP status code and phrase returned from the server in response to this second HTTP GET? Did the server explicitly return the file’s contents? Explain.


![11](https://github.com/gobi098/IPLabAssignment/assets/43345588/98760cbc-1da6-4112-b2a9-635f5831426f)

>The HTTP status and phrase returned from the server in response is HTTP/1.1 304 Not Modified\r\n


***

## 3. Start up your web browser, and make sure your browser’s cache is cleared, as discussed above.

i.Start up the Wireshark packet sniffer

ii.Enter the following URL into your browser http://gaia.cs.umass.edu/wireshark-labs/HTTP-wireshark-file3.html Your browser should display the rather lengthy US Bill of Rights.

iii.Stop Wireshark packet capture and enter “http” in the display-filter-specification window, so that only captured HTTP messages will be displayed.

![c](https://github.com/gobi098/IPLabAssignment/assets/43345588/3e867ae9-3ff9-4bd1-9564-0014f5f8004b)


## Answer the following questions:

### 12. How many HTTP GET request messages did your browser send? Which packet number in the trace contains the GET message for the Bill or Rights?


![12](https://github.com/gobi098/IPLabAssignment/assets/43345588/b728d6ab-c353-4d62-8cbb-ff9da6756874)

>2 HTTP GET request messages is sent to the server, Packet number 14 Contains the GET message for the Bill or Rights.


### 13. Which packet number in the trace contains the status code and phrase associated with the response to the HTTP GET request?


![13](https://github.com/gobi098/IPLabAssignment/assets/43345588/3bc1eed4-dfb3-43b8-9538-c19855e37dff)

>Packet number 20 contains the status code 200 and phrase associated with the response to the HTTP GET request is HTTP/1.1 200 OK (text/html)

### 14. What is the status code and phrase in the response?

![14](https://github.com/gobi098/IPLabAssignment/assets/43345588/11f2c216-e904-47ac-8ae9-e3bf9a51e630)

>The Status code and phrase in the response is 200 OK.

### 15. How many data-containing TCP segments were needed to carry the single HTTP response and the text of the Bill of Rights?

![15](https://github.com/gobi098/IPLabAssignment/assets/43345588/52ee8db5-49c7-419b-97be-350de7104a80)

>Four data TCP Segment is needed to carry the single HTTP Response 1340,1340,1340,841 for a total of 4861 Bytes.


***

## 4. Finally, let’s try visiting a website that is password-protected and examining the sequence of HTTP messages exchanged for such a site. The URL http://gaia.cs.umass.edu/wireshark-labs/protected_pages/HTTP-wireshark-file5.html is password protected. The username is “Wireshark-students” (without the quotes), and the password is “network” (again, without the quotes). So, let’s access this “secure” password-protected site.

Do the following:

i.Make sure your browser’s cache is cleared, as discussed above, and close your browser. Then, start up your browser

ii.Start up the Wireshark packet sniffer.

iii.Enter the following URL into your browser http://gaia.cs.umass.edu/wireshark-labs/protected_pages/HTTP-wiresharkfile5.html Type the requested username and password into the pop-up box.

iv.Stop Wireshark packet capture and enter “http” in the display-filter-specification window, so that only captured HTTP messages will be displayed later in the packet-listing window.

## Answer the following questions:

### 16. What is the server’s response (status code and phrase) in response to the initial HTTP GET message from your browser?

![16](https://github.com/gobi098/IPLabAssignment/assets/43345588/8e97f5c9-757f-4344-9ad4-872690ebb926)

>Server's response to the initial HTTP GET message is 401 Unauthorized.


### 17. When your browser sends the HTTP GET message for the second time, what new field is included in the HTTP GET message?

>Authorization Field is added along with the credentials that we entered, In the First HTTP GET message Authorization Field is Missing in the HTTP Column.

>First HTTP GET

![17 1](https://github.com/gobi098/IPLabAssignment/assets/43345588/84b248b5-4fb2-4d65-b5a0-855115266fa9)

>Second HTTP GET
![17 2](https://github.com/gobi098/IPLabAssignment/assets/43345588/5cf4e21e-8089-44b9-b396-3e7a3bb6b08f)



***









