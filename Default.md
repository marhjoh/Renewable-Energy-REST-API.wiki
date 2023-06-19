This endpoint is the server's root path level. It does not provide any functionality, but assists the user to navigate
in the server. The HTML file in linked up with a css file in order to provide a more clean look to the page, with the 
endpoints being displayed in an organized and easy-to-use format. It is possible to press the different endpoints to 
navigate to their respective endpoints.

```
REQUEST: GET
PATH: /energy/
```
<br>

# Version 1:
Basic functionality. Generates the HTML content dynamically as a string in Go, then writes it to the response writer using the fmt.Fprintf function. This creates a string output that contains the HTML code and links to other endpoints in the web service.

## Code structure:
```
package handlers

import (
	"assignment-2/internal/constants"
	"fmt"
	"log"
	"net/http"
)

// HandlerDefault is a handler for the /default endpoint.
func HandlerDefault(w http.ResponseWriter, r *http.Request) {
	// Ensure interpretation as HTML by client (browser)
	w.Header().Set("content-type", "text/html")

	// Offer information for redirection to paths
	output := "<h1>Welcome!<h1><h3>This service does not provide any functionality on root path level." +
		" Please try one of the paths below<h3>" +
		"<h5 style=\"background-color: lightblue; width: 250px;\">Current percentage of renewables:<br>" +
		"<a href=\"" + constants.CURRENT_PATH + "\">" + constants.CURRENT_PATH + "</a></h5>" +
		"<h5 style=\"background-color: lightblue; width: 250px;\">Historical percentages of renewables:<br>" +
		"<a href=\"" + constants.HISTORY_PATH + "\">" + constants.HISTORY_PATH + "</a></h5>" +
		"<h5 style=\"background-color: lightblue; width: 250px;\">Notification for webhooks:<br>" +
		"<a href=\"" + constants.NOTIFICATIONS_PATH + "\">" + constants.NOTIFICATIONS_PATH + "</a></h5>" +
		"<h5 style=\"background-color: lightblue; width: 250px;\">For status:<br>" +
		"<a href=\"" + constants.STATUS_PATH + "\">" + constants.STATUS_PATH + "</a></h5>"

	// Write output to client
	_, err := fmt.Fprintf(w, "%v", output)

	if err != nil {
		http.Error(w, http.StatusText(http.StatusInternalServerError), http.StatusInternalServerError)
		log.Println("Error when returning output.")
	}
}
```

<br>

## Default endpoint view:
![Default_endpoint_v1](uploads/67daa263fa2cf6a4d9af439eb31e412e/Default_endpoint_v1.png)

<br>

# Version 2: 
Uses HTML templates to generate the HTML content. This approach allows for more modular and maintainable HTML code.

## Code structure:
```
package handlers

import (
	"assignment-2/internal/constants"
	"html/template"
	"log"
	"net/http"
)

// DefaultPageData contains data for the default page.
type DefaultPageData struct {
	CurrentPath       string
	HistoryPath       string
	NotificationsPath string
	StatusPath        string
}

// HandlerDefault is a handler for the /default endpoint.
func HandlerDefault(w http.ResponseWriter, r *http.Request) {
	// Ensure interpretation as HTML by client (browser)
	w.Header().Set("content-type", "text/html")

	// Define the page data.
	pageData := DefaultPageData{
		CurrentPath:       constants.CURRENT_PATH,
		HistoryPath:       constants.HISTORY_PATH,
		NotificationsPath: constants.NOTIFICATIONS_PATH,
		StatusPath:        constants.STATUS_PATH,
	}

	// Parse the template.
	tmpl, err := template.ParseFiles("templates/default.html")
	if err != nil {
		http.Error(w, http.StatusText(http.StatusInternalServerError), http.StatusInternalServerError)
		log.Println("Error when parsing template.")
		return
	}

	// Render the template with the page data.
	err = tmpl.Execute(w, pageData)
	if err != nil {
		http.Error(w, http.StatusText(http.StatusInternalServerError), http.StatusInternalServerError)
		log.Println("Error when rendering template.")
	}
}
```

<br>

## Default endpoint view
![Default_endpoint_v2](uploads/deb5a7e2f4e52be6db9737895bec8ee3/Default_endpoint_v2.png)

<br>

# Version 3:
Used HTML templates to generate the HTML content, and also uses styling. 

## Code structure:
```
package handlers

import (
	"fmt"
	"github.com/PuerkitoBio/goquery"
	"log"
	"net/http"
	"os"
	"path/filepath"
	"strings"
)

// HandlerDefault is a handler for the /default endpoint.
func HandlerDefault(w http.ResponseWriter, _ *http.Request) {
	// Load HTML and CSS files
	html, err := loadFile("templates/default.html")
	if err != nil {
		http.Error(w, http.StatusText(http.StatusInternalServerError), http.StatusInternalServerError)
		log.Println("Error when reading HTML file.")
		return
	}
	css, err := loadFile("templates/style.css")
	if err != nil {
		http.Error(w, http.StatusText(http.StatusInternalServerError), http.StatusInternalServerError)
		log.Println("Error when reading CSS file.")
		return
	}

	// Parse HTML and add CSS styles
	doc, err := goquery.NewDocumentFromReader(strings.NewReader(html))
	if err != nil {
		http.Error(w, http.StatusText(http.StatusInternalServerError), http.StatusInternalServerError)
		log.Println("Error when parsing HTML.")
		return
	}
	style := fmt.Sprintf("<style>%s</style>", css)
	doc.Find("head").AppendHtml(style)

	// Write the modified HTML to the response
	w.Header().Set("Content-Type", "text/html; charset=utf-8")
	w.WriteHeader(http.StatusOK)
	docHtml, err := doc.Html()
	if err != nil {
		http.Error(w, http.StatusText(http.StatusInternalServerError), http.StatusInternalServerError)
		log.Println("Error when converting HTML to string.")
		return
	}

	if _, err := w.Write([]byte(docHtml)); err != nil {
		http.Error(w, http.StatusText(http.StatusInternalServerError), http.StatusInternalServerError)
		log.Println("Error when writing HTML to response writer.")
		return
	}
}

// loadFile takes a filename as a string and returns the contents of the file as a string.
// Returns: a string, or an error and an empty string.
func loadFile(filename string) (string, error) {
	path, err := filepath.Abs(filename)
	if err != nil {
		return "", err
	}
	file, err := os.ReadFile(path)
	if err != nil {
		return "", err
	}
	return string(file), nil
}
```

<br>

## Default endpoint view:
![Default_endpoint_v3](uploads/a650e515a2d8532d140c84e0762c67c1/Default_endpoint_v3.png)

<br>

# Desired version:
Uses HTML templates and CSS. More modular, maintainable and flexible. Created with Nicepage.

<br>

![Default_endpoint](uploads/dc13198e32f768096389208b2569bb82/Default_endpoint.png)


