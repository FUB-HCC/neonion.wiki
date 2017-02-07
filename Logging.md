### Disabling Logging:  
In **neonion/settings/default.py** change the value of `USER_LOGGING_ENABLED` into `False` in order to prevent user logging. This action will remove the Kibana-button from Neonion homepage.

### Adjusting Kibana:
In **neonion/settings/default.py** change the value of `KIBANA_URL` from `'http://127.0.0.1:5601'` into `'http://SERVER-ADDRESS:5601'`.

### Configuration to enable logging
```
#LOGGING_CONFIG 
KIBANA_URL = 'http://127.0.0.1:5601'
USER_LOGGING_ENABLED = True
LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'formatters': {
        'simple': {
            'format': '%(asctime)s %(message)s'
        },
    },
    'handlers': {
        'console': {
            'level': 'INFO',
            'class': 'logging.StreamHandler',
            'formatter': 'simple'
        },
        'file': {
            'level': 'DEBUG',
            'class': 'logging.FileHandler',
            'filename': '/srv/public/neonion.log',
	    'formatter': 'simple'
        },
    },
    'loggers': {
        'django': {
            'handlers': ['file'],
            'propagate': True,
	    'level':'INFO',
        },
        'django.request': {
            'handlers': ['console'],
            'level': 'ERROR',
            'propagate': False,
        },
        'documents': {
            'handlers': ['file'],
            'level': 'DEBUG',
        },
        'accounts': {
            'handlers': ['file'],
            'level': 'DEBUG',
        },
        'store': {
            'handlers': ['file'],
            'level': 'DEBUG',
        }
    }
}
```