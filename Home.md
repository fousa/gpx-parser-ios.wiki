Welcome to the gpx-parser-ios wiki!

FIX for desc populating name
GPXParser.m

-    `if ([elementName isEqualToString:@"desc"] &&  self.waypoint) {`

SHOULD BE
+    `if ([elementName isEqualToString:@"name"] &&  self.waypoint) {`

and

-    `if ([elementName isEqualToString:@"desc"] && self.waypoint) {`

SHOULD BE
+    `if ([elementName isEqualToString:@"name"] && self.waypoint) {`
