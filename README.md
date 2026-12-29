# munin_field_graph

This script provides a flexible alternative to Munin's default graph viewer.

Features:
 - filter by field
 - sort by cur,min,avg,max

```
sudo install -m 755 munin-cgi-fieldgraph /usr/lib/munin/cgi/
sudo install -m 644 fieldgraph.html /etc/munin/static/
echo 'ScriptAlias /munin-cgi/munin-cgi-fieldgraph /usr/lib/munin/cgi/munin-cgi-fieldgraph' \
  | sudo tee /etc/apache2/conf-available/munin-fieldgraph.conf
sudo a2enconf munin-fieldgraph && sudo systemctl reload apache2
```
