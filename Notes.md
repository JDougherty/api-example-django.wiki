drchrono.settings.INSTALLED_APPS contains 'social.apps.django_app.default', which is a wrapper for `social_django` ([ref](https://github.com/omab/python-social-auth/blob/master/social/apps/django_app/urls.py)). The python-social-auth docs refer to `social_django` for django integration ([ref](http://python-social-auth-docs.readthedocs.io/en/latest/configuration/django.html)). 

Possible feature additions: 
* "Check Out" functionality, e.g, some kind of feedback survey


# Reset snippet

	from random import randint
	import datetime as dt
	from drchrono.api import DrChrono
	from drchrono.models import AppointmentStatusHistory

	AppointmentStatusHistory.objects.all().delete()
	d=DrChrono('sTwo9IrXMbVP4jOdihr7A8Xo3E3lGT')

	apps=d.get_appointments(date_range='2017-04-24/2017-04-25')
	for p in apps:
		p['status'] = 'Complete'
		d.put_appointment(int(p['id']), p)
		arrived, in_session, complete = None, None, None
		for st in ['Arrived', 'In Session', 'Complete']:
		    a = AppointmentStatusHistory(appointment=int(p['id']), status=st)
		    a.save()
		    if st == 'Arrived':
		        a.timestamp = arrived = p['scheduled_time'] + dt.timedelta(minutes=randint(-9,9))
		    if st == 'In Session':
		        a.timestamp = in_session = arrived + dt.timedelta(minutes=randint(3, 15))
		    if st == 'Complete':
		        a.timestamp = complete = in_session + dt.timedelta(minutes=int(p['duration'])) + dt.timedelta(minutes=randint(-5,5))
		    a.save()



	for h in AppointmentStatusHistory.objects.all():
		print h.appointment, h.status, h.timestamp


