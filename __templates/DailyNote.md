---
date: <% tp.file.title %>
creationDate: <% tp.file.creation_date() %>
---
<%*
let dateString = tp.file.title;
const year = parseInt(dateString.slice(0, 4), 10);
const month = parseInt(dateString.slice(4, 6), 10) - 1; // Months are 0-based in Date object
const day = parseInt(dateString.slice(6, 8), 10);
const dateToday = new Date(year, month, day);

const dateTomorrow = new Date(dateToday);
dateTomorrow.setDate(dateToday.getDate() + 1);

const dateYesterday = new Date(dateToday);
dateYesterday.setDate(dateToday.getDate() - 1);

// Convert the dates back to the YYYYMMDD format.
// Use the local date components: toISOString() is UTC-based and would shift the date for many timezones.
const toYMD = (d) =>
  "" + d.getFullYear() + String(d.getMonth() + 1).padStart(2, "0") + String(d.getDate()).padStart(2, "0");
const TomorrowString = toYMD(dateTomorrow);
const YesterdayString = toYMD(dateYesterday);
%>
<< [[<% YesterdayString %>]] | [[<% TomorrowString %>]] >>

## To do today:

- [ ] If you see this note, please go to [[Readme]] for an explanation of this ELN template-vault, or to the [[Quick-start guide]] if you hate reading and just want to start.

![[Long-term todo]]

## Running experiments

![[Experiments.base#Kanban]]


## Random notes

