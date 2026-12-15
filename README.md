# ASSIGNMENT_2-Flutter
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';

void main() {
  runApp(const MyApp());
}

// نموذج بيانات لتخزين المسجلين وعرضهم في القائمة القابلة للحذف بالسحب
class RegistrationData {
  final String fullName;
  final String email;
  final String phone;
  final String major;
  final double experienceLevel;

  RegistrationData({
    required this.fullName,
    required this.email,
    required this.phone,
    required this.major,
    required this.experienceLevel,
  });
}

class MyApp extends StatefulWidget {
  const MyApp({super.key});

  @override
  State<MyApp> createState() => _MyAppState();
}

class _MyAppState extends State<MyApp> {
  // افتراضياً يتبع إعدادات النظام كما هو مطلوب
  ThemeMode _themeMode = ThemeMode.system;

  void _toggleTheme() {
    setState(() {
      if (_themeMode == ThemeMode.dark) {
        _themeMode = ThemeMode.light;
      } else {
        _themeMode = ThemeMode.dark;
      }
    });
  }

  // دالة لبناء الثيم الموحد (النهاري والليلي) وتطبيق الخط المخصص
  ThemeData _buildTheme(Brightness brightness) {
    final colorScheme = ColorScheme.fromSeed(
      seedColor: const Color(0xFF1E88E5), // اللون الأساسي للتطبيق
      brightness: brightness,
    );

    return ThemeData(
      useMaterial3: true,
      colorScheme: colorScheme,
      fontFamily: 'CustomAppFont', // تطبيق الخط على مستوى الثيم بالكامل
      textTheme: const TextTheme(
        headlineMedium: TextStyle(fontWeight: FontWeight.bold, fontSize: 24),
        titleLarge: TextStyle(fontWeight: FontWeight.w700, fontSize: 20),
        bodyLarge: TextStyle(fontSize: 16),
        bodyMedium: TextStyle(fontSize: 14),
      ),
      // تنسيق الأزرار الحديثة عبر الثيم
      filledButtonTheme: FilledButtonThemeData(
        style: FilledButton.styleFrom(
          padding: const EdgeInsets.symmetric(horizontal: 24, vertical: 14),
          shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(12)),
        ),
      ),
      outlinedButtonTheme: OutlinedButtonThemeData(
        style: OutlinedButton.styleFrom(
          padding: const EdgeInsets.symmetric(horizontal: 24, vertical: 14),
          shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(12)),
        ),
      ),
      inputDecorationTheme: InputDecorationTheme(
        border: OutlineInputBorder(borderRadius: BorderRadius.circular(12)),
        filled: true,
      ),
    );
  }

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Assignment 2 App',
      debugShowCheckedModeBanner: false,
      theme: _buildTheme(Brightness.light),
      darkTheme: _buildTheme(Brightness.dark),
      themeMode: _themeMode,
      home: HomeA1Screen(
        themeMode: _themeMode,
        onToggleTheme: _toggleTheme,
      ),
    );
  }
}

// ============================================================================
// PART 1: شاشة A1 مع تطبيق ألوان ونصوص الثيم فقط + زر تبديل الثيم
// ============================================================================
class HomeA1Screen extends StatelessWidget {
  final ThemeMode themeMode;
  final VoidCallback onToggleTheme;

  const HomeA1Screen({
    super.key,
    required this.themeMode,
    required this.onToggleTheme,
  });

  @override
  Widget build(BuildContext context) {
    // استدعاء الألوان والنصوص من الثيم فقط (بدون أي ألوان ثابتة مثل Colors.red)
    final colorScheme = Theme.of(context).colorScheme;
    final textTheme = Theme.of(context).textTheme;
    final isDark = Theme.of(context).brightness == Brightness.dark;

    return Scaffold(
      appBar: AppBar(
        title: Text('A1 Restyled Screen', style: textTheme.titleLarge),
        backgroundColor: colorScheme.surfaceContainerHighest,
        actions: [
          // زر تبديل الثيم (IconButton)
          IconButton(
            tooltip: 'Toggle Theme',
            icon: Icon(
              isDark ? Icons.light_mode : Icons.dark_mode,
              color: colorScheme.primary,
            ),
            onPressed: onToggleTheme,
          ),
        ],
      ),
      body: Padding(
        padding: const EdgeInsets.all(20.0),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.stretch,
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Card(
              color: colorScheme.primaryContainer,
              child: Padding(
                padding: const EdgeInsets.all(20.0),
                child: Column(
                  children: [
                    Icon(
                      Icons.palette_outlined,
                      size: 48,
                      color: colorScheme.onPrimaryContainer,
                    ),
                    const SizedBox(height: 12),
                    Text(
                      'Welcome to A1 Screen',
                      style: textTheme.headlineMedium?.copyWith(
                        color: colorScheme.onPrimaryContainer,
                      ),
                      textAlign: TextAlign.center,
                    ),
                    const SizedBox(height: 8),
                    Text(
                      'All colors and fonts in this screen are strictly derived from Theme.of(context).',
                      style: textTheme.bodyLarge?.copyWith(
                        color: colorScheme.onPrimaryContainer,
                      ),
                      textAlign: TextAlign.center,
                    ),
                  ],
                ),
              ),
            ),
            const SizedBox(height: 24),
            FilledButton.icon(
              onPressed: () {
                Navigator.push(
                  context,
                  MaterialPageRoute(
                    builder: (_) => RegistrationScreen(
                      onToggleTheme: onToggleTheme,
                    ),
                  ),
                );
              },
              icon: const Icon(Icons.app_registration),
              label: const Text('Go to Registration Form (Part 2)'),
            ),
          ],
        ),
      ),
    );
  }
}

// ============================================================================
// PART 2: شاشة التسجيل (Form + Validation + Gestures)
// ============================================================================
class RegistrationScreen extends StatefulWidget {
  final VoidCallback onToggleTheme;

  const RegistrationScreen({super.key, required this.onToggleTheme});

  @override
  State<RegistrationScreen> createState() => _RegistrationScreenState();
}

class _RegistrationScreenState extends State<RegistrationScreen> {
  final _formKey = GlobalKey<FormState>();

  // للتحقق الفوري أثناء الكتابة بعد أول محاولة إرسال فاشلة
  AutovalidateMode _autovalidateMode = AutovalidateMode.disabled;

  // Controllers للحقول النصية
  final _nameController = TextEditingController();
  final _emailController = TextEditingController();
  final _passwordController = TextEditingController();
  final _phoneController = TextEditingController();

  // متغيرات الحقول الأخرى
  bool _obscurePassword = true;
  String? _selectedMajor;
  bool _acceptedTerms = false;
  double _experienceLevel = 3.0;

  // قائمة لتخزين الطلبات المسجلة لتطبيق ميزة السحب للحذف (Dismissible)
  final List<RegistrationData> _submittedUsers = [];

  final List<String> _majors = [
    'Computer Science',
    'Artificial Intelligence',
    'Software Engineering',
    'Cybersecurity',
  ];

  @override
  void dispose() {
    _nameController.dispose();
    _emailController.dispose();
    _passwordController.dispose();
    _phoneController.dispose();
    super.dispose();
  }

  void _submitForm() {
    final isValid = _formKey.currentState!.validate();

    if (!isValid) {
      // تفعيل التحقق الفوري عند الكتابة بعد أول فشل
      setState(() {
        _autovalidateMode = AutovalidateMode.onUserInteraction;
      });
      return;
    }

    // حفظ القيم
    _formKey.currentState!.save();

    final newEntry = RegistrationData(
      fullName: _nameController.text.trim(),
      email: _emailController.text.trim(),
      phone: _phoneController.text.trim(),
      major: _selectedMajor!,
      experienceLevel: _experienceLevel,
    );

    setState(() {
      _submittedUsers.insert(0, newEntry);
    });

    // 1. إظهار SnackBar
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(
        content: const Text('Registration submitted successfully!'),
        backgroundColor: Theme.of(context).colorScheme.primary,
      ),
    );

    // 2. إظهار AlertDialog بملخص البيانات
    showDialog(
      context: context,
      builder: (ctx) {
        final textTheme = Theme.of(ctx).textTheme;
        return AlertDialog(
          title: Text('Registration Summary', style: textTheme.titleLarge),
          content: Column(
            mainAxisSize: MainAxisSize.min,
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              Text('Full Name: ${newEntry.fullName}', style: textTheme.bodyMedium),
              Text('Email: ${newEntry.email}', style: textTheme.bodyMedium),
              Text('Phone: ${newEntry.phone}', style: textTheme.bodyMedium),
              Text('Major: ${newEntry.major}', style: textTheme.bodyMedium),
              Text(
                'Experience Level: ${newEntry.experienceLevel.toInt()} / 5',
                style: textTheme.bodyMedium,
              ),
            ],
          ),
          actions: [
            TextButton(
              onPressed: () => Navigator.of(ctx).pop(),
              child: const Text('OK'),
            ),
          ],
        );
      },
    );
  }

  void _resetForm() {
    _formKey.currentState!.reset();
    _nameController.clear();
    _emailController.clear();
    _passwordController.clear();
    _phoneController.clear();

    setState(() {
      _selectedMajor = null;
      _acceptedTerms = false;
      _experienceLevel = 3.0;
      _autovalidateMode = AutovalidateMode.disabled;
    });
  }

  @override
  Widget build(BuildContext context) {
    final colorScheme = Theme.of(context).colorScheme;
    final textTheme = Theme.of(context).textTheme;
    final isDark = Theme.of(context).brightness == Brightness.dark;

    return Scaffold(
      appBar: AppBar(
        title: Text('Registration Form', style: textTheme.titleLarge),
        actions: [
          IconButton(
            icon: Icon(isDark ? Icons.light_mode : Icons.dark_mode),
            onPressed: widget.onToggleTheme,
          ),
        ],
      ),
      body: SingleChildScrollView(
        padding: const EdgeInsets.all(16.0),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.stretch,
          children: [
            Form(
              key: _formKey,
              autovalidateMode: _autovalidateMode,
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.stretch,
                children: [
                  // 1. Full Name (مطلوب + 3 أحرف على الأقل)
                  TextFormField(
                    controller: _nameController,
                    decoration: const InputDecoration(
                      labelText: 'Full Name',
                      prefixIcon: Icon(Icons.person),
                    ),
                    validator: (value) {
                      if (value == null || value.trim().isEmpty) {
                        return 'Full name is required';
                      }
                      if (value.trim().length < 3) {
                        return 'Full name must be at least 3 characters';
                      }
                      return null;
                    },
                  ),
                  const SizedBox(height: 16),

                  // 2. Email (لوحة مفاتيح إيميل + التحقق بنمط Regex)
                  TextFormField(
                    controller: _emailController,
                    keyboardType: TextInputType.emailAddress,
                    decoration: const InputDecoration(
                      labelText: 'Email Address',
                      prefixIcon: Icon(Icons.email),
                    ),
                    validator: (value) {
                      if (value == null || value.trim().isEmpty) {
                        return 'Email is required';
                      }
                      final emailRegex = RegExp(r'^[\w-\.]+@([\w-]+\.)+[\w-]{2,4}$');
                      if (!emailRegex.hasMatch(value.trim())) {
                        return 'Enter a valid email address (e.g. user@domain.com)';
                      }
                      return null;
                    },
                  ),
                  const SizedBox(height: 16),

                  // 3. Password (مخفي + 8 أحرف على الأقل + زر إظهار/إخفاء)
                  TextFormField(
                    controller: _passwordController,
                    obscureText: _obscurePassword,
                    decoration: InputDecoration(
                      labelText: 'Password',
                      prefixIcon: const Icon(Icons.lock),
                      suffixIcon: IconButton(
                        icon: Icon(
                          _obscurePassword ? Icons.visibility : Icons.visibility_off,
                        ),
                        onPressed: () {
                          setState(() {
                            _obscurePassword = !_obscurePassword;
                          });
                        },
                      ),
                    ),
                    validator: (value) {
                      if (value == null || value.isEmpty) {
                        return 'Password is required';
                      }
                      if (value.length < 8) {
                        return 'Password must be at least 8 characters';
                      }
                      return null;
                    },
                  ),
                  const SizedBox(height: 16),

                  // 4. Phone / Age (يقبل أرقام فقط باستخدام inputFormatters)
                  TextFormField(
                    controller: _phoneController,
                    keyboardType: TextInputType.number,
                    inputFormatters: [
                      FilteringTextInputFormatter.digitsOnly,
                    ],
                    decoration: const InputDecoration(
                      labelText: 'Phone Number (Digits Only)',
                      prefixIcon: Icon(Icons.phone),
                    ),
                    validator: (value) {
                      if (value == null || value.isEmpty) {
                        return 'Phone number is required';
                      }
                      if (value.length < 9) {
                        return 'Enter a valid phone number (at least 9 digits)';
                      }
                      return null;
                    },
                  ),
                  const SizedBox(height: 16),

                  // 5. Major / Country (DropdownButtonFormField مطلوب)
                  DropdownButtonFormField<String>(
                    value: _selectedMajor,
                    decoration: const InputDecoration(
                      labelText: 'Select Major',
                      prefixIcon: Icon(Icons.school),
                    ),
                    items: _majors.map((major) {
                      return DropdownMenuItem(
                        value: major,
                        child: Text(major),
                      );
                    }).toList(),
                    onChanged: (value) {
                      setState(() {
                        _selectedMajor = value;
                      });
                    },
                    validator: (value) {
                      if (value == null || value.isEmpty) {
                        return 'Please select your major';
                      }
                      return null;
                    },
                  ),
                  const SizedBox(height: 16),

                  // 6. Experience Level (Slider مع تقسيمات وملصق)
                  Container(
                    padding: const EdgeInsets.all(12),
                    decoration: BoxDecoration(
                      color: colorScheme.surfaceContainerLow,
                      borderRadius: BorderRadius.circular(12),
                      border: Border.all(color: colorScheme.outlineVariant),
                    ),
                    child: Column(
                      crossAxisAlignment: CrossAxisAlignment.start,
                      children: [
                        Text(
                          'Experience Level: ${_experienceLevel.toInt()} / 5',
                          style: textTheme.bodyLarge,
                        ),
                        Slider(
                          value: _experienceLevel,
                          min: 1,
                          max: 5,
                          divisions: 4,
                          label: _experienceLevel.toInt().toString(),
                          onChanged: (val) {
                            setState(() {
                              _experienceLevel = val;
                            });
                          },
                        ),
                      ],
                    ),
                  ),
                  const SizedBox(height: 12),

                  // 7. Terms Checkbox داخل FormField للتحقق من تحديده
                  FormField<bool>(
                    initialValue: _acceptedTerms,
                    validator: (value) {
                      if (!_acceptedTerms) {
                        return 'You must accept the terms and conditions';
                      }
                      return null;
                    },
                    builder: (formFieldState) {
                      return Column(
                        crossAxisAlignment: CrossAxisAlignment.start,
                        children: [
                          CheckboxListTile(
                            contentPadding: EdgeInsets.zero,
                            title: Text(
                              'I agree to the Terms and Conditions',
                              style: textTheme.bodyMedium,
                            ),
                            value: _acceptedTerms,
                            controlAffinity: ListTileControlAffinity.leading,
                            onChanged: (val) {
                              setState(() {
                                _acceptedTerms = val ?? false;
                                formFieldState.didChange(_acceptedTerms);
                              });
                            },
                          ),
                          if (formFieldState.hasError)
                            Padding(
                              padding: const EdgeInsets.only(left: 12.0),
                              child: Text(
                                formFieldState.errorText!,
                                style: textTheme.bodySmall?.copyWith(
                                  color: colorScheme.error,
                                ),
                              ),
                            ),
                        ],
                      );
                    },
                  ),
                  const SizedBox(height: 20),

                  // أزرار Submit و Reset بالتنسيق الحديث
                  Row(
                    children: [
                      Expanded(
                        child: OutlinedButton(
                          onPressed: _resetForm,
                          child: const Text('Reset'),
                        ),
                      ),
                      const SizedBox(width: 12),
                      Expanded(
                        flex: 2,
                        child: FilledButton(
                          onPressed: _submitForm,
                          child: const Text('Submit'),
                        ),
                      ),
                    ],
                  ),
                ],
              ),
            ),

            // ================================================================
            // Gesture Interaction: قائمة المسجلين مع ميزة السحب للحذف (Dismissible)
            // ================================================================
            if (_submittedUsers.isNotEmpty) ...[
              const SizedBox(height: 32),
              Text(
                'Submitted Registrations (Swipe left/right to delete)',
                style: textTheme.titleMedium,
              ),
              const SizedBox(height: 8),
              ListView.builder(
                shrinkWrap: true,
                physics: const NeverScrollableScrollPhysics(),
                itemCount: _submittedUsers.length,
                itemBuilder: (context, index) {
                  final user = _submittedUsers[index];
                  return Dismissible(
                    key: ValueKey('${user.email}_$index'),
                    background: Container(
                      alignment: Alignment.centerRight,
                      padding: const EdgeInsets.symmetric(horizontal: 20),
                      decoration: BoxDecoration(
                        color: colorScheme.errorContainer,
                        borderRadius: BorderRadius.circular(12),
                      ),
                      child: Icon(Icons.delete, color: colorScheme.onErrorContainer),
                    ),
                    onDismissed: (_) {
                      setState(() {
                        _submittedUsers.removeAt(index);
                      });
                      ScaffoldMessenger.of(context).showSnackBar(
                        SnackBar(content: Text('${user.fullName} deleted')),
                      );
                    },
                    child: Card(
                      child: ListTile(
                        leading: CircleAvatar(
                          backgroundColor: colorScheme.primaryContainer,
                          child: Text(
                            user.fullName[0].toUpperCase(),
                            style: TextStyle(color: colorScheme.onPrimaryContainer),
                          ),
                        ),
                        title: Text(user.fullName, style: textTheme.bodyLarge),
                        subtitle: Text(
                          '${user.major} • Level ${user.experienceLevel.toInt()}',
                          style: textTheme.bodyMedium,
                        ),
                      ),
                    ),
                  );
                },
              ),
            ],
          ],
        ),
      ),
    );
  }
}
