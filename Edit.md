## Edit

* **Add Point** ShortCut[Ctrl + O]

![Add Point](https://private-user-images.githubusercontent.com/26113670/307304934-3439cd39-523d-4ad7-a4a3-5edbb02d9ebc.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDg2ODc1NTksIm5iZiI6MTcwODY4NzI1OSwicGF0aCI6Ii8yNjExMzY3MC8zMDczMDQ5MzQtMzQzOWNkMzktNTIzZC00YWQ3LWE0YTMtNWVkYmIwMmQ5ZWJjLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDAyMjMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwMjIzVDExMjA1OVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTljNzI2OGJjMjY4MjQ1NDlkMWJmMzkzNGZjN2Y2ODc4ZGU0N2UxNzgzYjhiMjQ4NmE0N2Q5OGYyZDI2NjVkYjYmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.ZfOO7dABwvaSBLpciq86PthTXjwVKZ7aUQPrRbms3WQ)


* **Add Process** ShortCut[Ctrl + R] - select process and provide starting point by clicking on chart or type value in start box. For most processes, there are few calculation type methods.  
Use Customize - to adjust start point, end point, process label and line color

![Add Process](https://private-user-images.githubusercontent.com/26113670/307304952-7b276d28-6bc7-4e76-97f5-064a58304e87.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDg2ODc1NTksIm5iZiI6MTcwODY4NzI1OSwicGF0aCI6Ii8yNjExMzY3MC8zMDczMDQ5NTItN2IyNzZkMjgtNmJjNy00ZTc2LTk3ZjUtMDY0YTU4MzA0ZTg3LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDAyMjMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwMjIzVDExMjA1OVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWQ3ZGVkMzE1Y2Q4ZWQ4NjI5OGI5NmYzNmM1ZTA4YzE2ZjAwOTE5NGU3NjY4ZTlmNWJjYTVlYmMxN2FjNmRhMjAmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.Sr6YYIjpt972gesixfzYYdaCfyLkjxkAeN_CvhNfdZ0)

* **Edit/Delete** - ShortCut[Ctrl + D] This allow you to delete points or processes and edit labels and color.

* **Epsilon** - knowing your process direction defined as dh/dx will allow you to draw on chart. After selecting epsilon click start point (click on chart) then specify epsilon (Default is 2501) direction value and then endpoint is calculated from the given Humidity Ratio value.(epsilon = 2501 follow enthalpy line)
This is used to replicate room process or cooling if know direction is adopted from previous work. This is vary often part of Mollier Chart. Reference in Polish [here](https://wis.pwr.edu.pl/download/MEDU0dLRhucw8CSBAPUV8MNGMPCCU2BgQYBRJZZl4gRhobTQgmAVgmUSRnFX0YNA1FTB4d,GqM2ggGCEgCXMMbCcNKiYoIHEhNx0bKT97bENmNH80Px4nYi0PNnsYYxApMgJxZzVmLXdyUQ/4_przemiany_i-x_4.pdf)

* **SHR** - known as sensible heat ratio which is a ratio of sensible heat load to total heat load. Once selected click on chart to specify Start Point and then provide SHR value [0-1] default is 0.85. It will draw the process with grey dash line from x=0 till x= max on chart. Default value for SHR can be referenced [here](https://www.engineeringtoolbox.com/shr-sensible-heat-ratio-d_700.html)
