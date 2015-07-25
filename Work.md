### Week 1 (June 23-26)
- This week is mostly dedicated to setting up the application to our development machines. We were given quick lectures about CodeIgniter, and git workflow. At the end of the week, The modules we're distributed. Our team is assigned to implement an add external link feature to user libraries that acts like a bookmark for better organization of related resources in a user's library.

### Week 2 (June 29 - July 3)
- We started planning the structure of the table that we will need to implement the feature. We also reviewed the existing code that we will be editing. We had a hard time tracing the code and recognizing  its flow because we are not familiar with the conventions used. We also have little knowledge about ajax and javascript which the application relies heavily on. Our supervisors noticed this and gave us crash courses on ajax and jQuery to help us.
<br/>
<br/>
The first progress we made is being able to add links to a certain folder in the library but the changes are not yet visible in the UI. Next is we did a workaround in the function of folder deletion to cascade delete links because it only works on cases saved in the folder.
<br/>
<br/>
I started working in the UI making the added links visible and adding a site preview for the link. We used iframes for the site previews but most of the sites does not permit cross origin framing. Luckily we found a third party application to overcome this. It fetches the html of the requested site. 
<br/>
<br/>
` /** uses whateverorigin.org to fetch the html of the URL and displays it in an iframe  **/
  $.getJSON('http:/
/whateverorigin.org/get?url=' + encodeURIComponent(url) + '&callback=?',                function(data){detail.find('.link-preview').html("<iframe id='outputframe' id='if1' width='100%' height='300' style='visibility:visible' src='data:text/html;charset=utf-8," +escape(data.contents)+"'>   </iframe>"
  );`
<br/>
<br/>
After some few testings, few found out that the library page is vulnerable to javascript code injection so we used html entities to fix it. Then we presented our module.
<br/>
<br/>
After that, We started with the next module that we need to implement. It is about statistically viewing the activities of user groups. For this module we need to use mongodb for the database and chartjs for presentations of graphs and trends. It's the first time we encountered those technologies so we just spent the day studying them and tracing how the app monitors individual user activities.
<br/>
<br/>
We decided to just use a single query to fetch all the activities of a user group and just filter the result client-side using javascript to present them in the charts. We started working for a pie chart prototype to display the distribution of actions by the groups for the admin to monitor how the group is using the app.
<br/>
<br/>
`var context = document.getElementById('actions').getContext('2d');
var canvas = document.getElementById('actions');
var helpers = Chart.helpers;
var actionsChart = new Chart(context).Doughnut(doughnutData, {
	tooltipTemplate: "<%if (label){%><%=label%>: <%}%><%= value %>",
        percentageInnerCutout: 40,
        responsive: true,
        segmentStrokeColor: "grey",
	legendTemplate: "<ul class=\"<%=name.toLowerCase()%>-legend\" style=\"list-style-type: none;\"><% for (var i=0; i<segments.length; i++){%><li><span style=\"background-color:<%=segments[i].fillColor%>\">&nbsp&nbsp&nbsp&nbsp</span><%if(segments[i].label){%>&nbsp&nbsp<%=segments[i].label%> : <%= segments[i].value %><%}%></li><%}%></ul>",
	animateRotate: true
	});`
<br/>
<br/>

### Week 3 (July 6-10)
- We searched for using mongodb queries in CodeIgniter to retrieve results with a given date range
<br/>
<br/>
`$start = new MongoDate(strtotime($fromDate));`
 `$end = new MongoDate(strtotime($toDate));`

 `return $this->collection->find(array("groupId" => $group_id, "timestamp" => array('$gt' => $start, '$lt' => $end)));`
<br/>
<br/>
 I started working in the UI by adding another pie chart that summarizes the site categories the user group is visiting. I also started working for a proper UI for the page.
<br/>
<br/>
I also worked on notifications if there are no available data within the given range and adding a print to pdf functionalities to the chart.
<br/>
<br/>
We presented our modules to the co-founders of the company and gave us some suggestions and requested some changes.

### Week 4 (July 13-16)
- I removed the site preview for the links in the library because of a co-founder's request and replaced it with immediately opening the link in a new tab when clicked. I was quite disappointed because I did some work in making the site preview and quite satisfied with what I did. I also did some changes in the color scheme for the first module.
<br/>
<br/>
I updated the categories chart so it will display all the actions in a particular site category (e.g, category: cases, actions:download_to_pdf, view, search, save_to_library) and also did some bug fixes.
<br/>
<br/>
We started working on monitoring rankings made by the group (e.g. most viewed cases, most downloaded forms) 
<br/>
<br/>
I did some improvements in the UI by separating the pie charts, line graph, and rankings by tabs for the page to look more organized. Tooltips for the pie charts and minor UI improvements are also made.

### Week 5 (July 20-24 )
- We already presented the modules, one of our supervisor started integrating them to the master branch and we also had an introduction to Ruby on Rails. We we're given an individual exercise using rails to develop a twitter-like app.
<br/>
<br/>
We spent a day just studying Ruby on Rails before we started creating the project. After implementing the  sign up, authentication and session handling, We had troubles with ajax in rails so our supervisors lend us a hand.