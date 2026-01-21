import 'package:flutter/material.dart';

void main() {
  runApp(RamadanApp());
}

class RamadanApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'رمضان يجمعنا',
      theme: ThemeData(
        primarySwatch: Colors.orange,
      ),
      home: RamadanHomePage(),
    );
  }
}

class RamadanHomePage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('رمضان يجمعنا'),
      ),
      body: ListView(
        children: [
          ListTile(
            leading: Icon(Icons.calendar_today),
            title: Text('تقويم رمضان'),
            onTap: () {
              // Navigate to Ramadan Calendar page
            },
          ),
          ListTile(
            leading: Icon(Icons.food_bank),
            title: Text('وصفات رمضان'),
            onTap: () {
              // Navigate to Recipes page
            },
          ),
          ListTile(
            leading: Icon(Icons.prayer),
            title: Text('أدعية رمضان'),
            onTap: () {
              // Navigate to Duas page
            },
          ),
          ListTile(
            leading: Icon(Icons.photo),
            title: Text('مشاركة الصور'),
            onTap: () {
              // Navigate to Share Photos page
            },
          ),
          ListTile(
            leading: Icon(Icons.event),
            title: Text('المناسبات الرمضانية'),
            onTap: () {
              // Navigate to Events page
            },
          ),
        ],
      ),
    );
  }
}
