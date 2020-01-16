## Ajax

Some of the code loads tecx/html via Ajax. Eg Switching from Graph to Reading

However, it is best to load only the data needed to update page and have javascript change the page base on the data. A react or angular served site would be best but keeping it simple for now.

As an example of just using jquery ajax call.

function loadReport(url, type) {
        $.ajax({
            url: url,
            data: {type: type},
            dataType: 'json',
            success: function(data) {
                console.log(data)
                updateMessages(data.messages);
                displayReport(data.success, type)
            }
        });
    }

In django view code something like this generates both data.messages and data.success. This means returning a JSON response with both messages for django's messaging system as well as the data to uses.

''' Leaving this as an example of ajax request working with messages
https://stackoverflow.com/questions/13256817/django-how-to-show-messages-under-ajax-function
'''
def load_report_reading_types(request):
    data = {}
    success = {}
    try:
        season = get_current_season()
        sites = Site.objects.all()
        site_arr = []
        for site in sites:
            dates = get_site_season_start_end(site, season)
            missing_site = Site.objects.filter(~Q(readings__type=2, readings__date__range=(dates.period_from, dates.period_to))).values()
            site_arr.append({ 'site': list(missing_site) })
        success = { 'sites' : list(site_arr) }

    except Exception as e:
        messages.error(request, "Error Loading Report: " + str(e))

    django_messages = []
    messages.error(request, "Error Loading Report: ")
    for message in messages.get_messages(request):
        django_messages.append({
            "level": message.level,
            "message": message.message,
            "extra_tags": message.tags,
        })
    data['success'] = success
    data['messages'] = django_messages
    return JsonResponse(data)

Example that uses data.messages to update the messages displayed in web page

function updateMessages(messages){
    $("#div_messages").empty();
    $.each(messages, function (i, m) {
                    $("#div_messages").append("<div class='alert " + m.extra_tags + " alert-dismissible' role='alert'>" +
                    "<button type='button' class='close' data-dismiss='alert' aria-label='Close'>" +
                    "<span aria-hidden='true'>&times;</span>" +
                    "</button>" +
                    m.message + "</div>");
    });
}