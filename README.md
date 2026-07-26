# telecom-group-ctg
<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>টেলিকম গ্রুপ চট্টগ্রাম সিটি | সদস্য নিবন্ধন পোর্টাল</title>
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', Arial, sans-serif; }
        body { background-color: #0b1a30; color: #fff; line-height: 1.6; padding: 20px 10px; }
        .wrapper { max-width: 1100px; margin: 0 auto; background: rgba(255,255,255,0.03); border: 1px solid rgba(255,255,255,0.1); border-radius: 12px; padding: 30px 20px; box-shadow: 0 10px 30px rgba(0,0,0,0.5); }
        
        /* Banner Graphics Section */
        .banner { text-align: center; border-bottom: 2px solid #00d2ff; padding-bottom: 25px; margin-bottom: 30px; position: relative; }
        .banner h1 { font-size: 2.3rem; color: #00d2ff; text-transform: uppercase; letter-spacing: 1px; }
        .banner h2 { font-size: 1.6rem; margin-top: 5px; color: #fff; }
        .banner p { font-size: 1rem; color: #a0aec0; margin-top: 10px; font-style: italic; }
        
        /* Core Perks Grid Row */
        .perks-row { display: grid; grid-template-columns: repeat(auto-fit, minmax(160px, 1fr)); gap: 15px; margin-bottom: 35px; text-align: center; }
        .perk-box { background: rgba(0, 210, 255, 0.08); border: 1px solid rgba(0, 210, 255, 0.2); padding: 12px 8px; border-radius: 6px; font-size: 0.85rem; color: #e2e8f0; }

        /* Multi-column Grid Structure Layout */
        .form-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 25px; }
        @media(max-width: 900px) { .form-grid { grid-template-columns: 1fr; } }
        
        /* Functional Card Containers */
        .section-card { background: #132743; border-radius: 8px; padding: 20px; border-top: 4px solid #0056b3; box-shadow: 0 4px 15px rgba(0,0,0,0.2); display: flex; flex-direction: column; justify-content: space-between; }
        .card-title { font-size: 1.15rem; color: #00d2ff; margin-bottom: 15px; border-bottom: 1px solid rgba(255,255,255,0.1); padding-bottom: 8px; display: flex; align-items: center; gap: 8px; }
        
        /* Interactive Input Component Fields */
        .field-group { margin-bottom: 15px; }
        label { display: block; font-size: 0.9rem; color: #cbd5e0; margin-bottom: 6px; }
        label span { color: #ff4d4d; }
        input[type="text"], input[type="email"], input[type="date"], textarea, select { width: 100%; padding: 10px; border-radius: 5px; border: 1px solid #2d3748; background: #1a202c; color: #fff; font-size: 0.9rem; outline: none; transition: 0.3s; }
        input:focus, textarea:focus, select:focus { border-color: #00d2ff; box-shadow: 0 0 5px rgba(0,210,255,0.4); }
        
        /* File Upload UI Module Component */
        .upload-zone { border: 2px dashed #2d3748; padding: 15px; text-align: center; border-radius: 6px; background: rgba(0,0,0,0.2); cursor: pointer; transition: 0.3s; }
        .upload-zone:hover { border-color: #00d2ff; background: rgba(0, 210, 255, 0.02); }
        .upload-zone p { font-size: 0.8rem; color: #a0aec0; margin-top: 5px; }

        /* Checklist Options Elements */
        .checkbox-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 10px; margin-top: 5px; }
        .check-item { display: flex; align-items: center; gap: 6px; font-size: 0.85rem; color: #cbd5e0; }
        .check-item input { accent-color: #00d2ff; cursor: pointer; }

        /* Single Explicit Statement Rules Block */
        .statement-list { display: flex; flex-direction: column; gap: 10px; }
        .statement-item { display: flex; align-items: flex-start; gap: 8px; font-size: 0.85rem; color: #cbd5e0; }
        .statement-item input { margin-top: 4px; accent-color: #48bb78; }

        /* Global Execution Footer Navigation Bar */
        .footer-action { margin-top: 35px; border-top: 1px solid rgba(255,255,255,0.1); padding-top: 25px; display: flex; flex-direction: column; align-items: center; gap: 15px; }
        .submit-btn { background: #48bb78; color: #fff; border: none; padding: 14px 40px; font-size: 1.1rem; font-weight: bold; border-radius: 6px; cursor: pointer; width: 100%; max-width: 400px; transition: 0.3s; text-transform: uppercase; box-shadow: 0 4px 10px rgba(72,187,120,0.3); }
        .submit-btn:hover { background: #38a169; transform: translateY(-2px); }
        
        .base-info-bar { width: 100%; display: flex; justify-content: space-between; flex-wrap: wrap; gap: 15px; background: rgba(0,0,0,0.4); padding: 15px; border-radius: 6px; font-size: 0.85rem; color: #a0aec0; border-left: 4px solid #00d2ff; margin-top: 15px; }
    </style>
</head>
<body>

<div class="wrapper">
    <!-- Header Block -->
    <header class="banner">
        <h1>টেলিকম গ্রুপ</h1>
        <h2>চট্টগ্রাম সিটি</h2>
        <p>— একসাথে এগিয়ে চলি, নিরাপদ টেলিকম ব্যবসা গড়ি —</p>
    </header>

    <!-- Value Badges Grid -->
    <div class="perks-row">
        <div class="perk-box">🤝 নির্ভরযোগ্য ব্যবসায়িক নেটওয়ার্ক</div>
        <div class="perk-box">🛡️ প্রতারণা প্রতিরোধে তথ্য বিনিময়</div>
        <div class="perk-box">📱 টেলিকম ও মোবাইল ব্যাংকিং আপডেট</div>
        <div class="perk-box">📦 পাইকারী পণ্য ও অফারের তথ্য</div>
        <div class="perk-box">💡 সহযোগিতা ও ব্যবসায়িক সমর্থন</div>
        <div class="perk-box">📞 জরুরি সহায়তা ও আলোচনা</div>
    </div>

    <!-- Active Form Gateway Connection -->
    <!-- Replace your-form-id with a free ID from formspree.io to collect data securely to your inbox -->
    <form action="https://formspree.io" method="POST" enctype="multipart/form-data">
        
        <div class="form-grid">
            
            <!-- SECTION 1: Personal Data Information -->
            <div class="section-card">
                <div>
                    <div class="card-title">👤 ১. ব্যক্তিগত তথ্য</div>
                    <div class="field-group">
                        <label>১. পূর্ণ নাম <span>*</span></label>
                        <input type="text" name="full_name" placeholder="আপনার পূর্ণ নাম লিখুন" required>
                    </div>
                    <div class="field-group">
                        <label>২. মোবাইল নম্বর <span>*</span></label>
                        <input type="text" name="mobile_number" placeholder="01XXXXXXXXX" required>
                    </div>
                    <div class="field-group">
                        <label>৩. WhatsApp নম্বর <span>*</span></label>
                        <input type="text" name="whatsapp_number" placeholder="01XXXXXXXXX" required>
                    </div>
                    <div class="field-group">
                        <label>৪. ই-মেইল (যদি থাকে)</label>
                        <input type="email" name="email" placeholder="example@email.com">
                    </div>
                    <div class="field-group">
                        <label>৫. জন্মতারিখ</label>
                        <input type="date" name="birth_date">
                    </div>
                    <div class="field-group">
                        <label>৬. বর্তমান ঠিকানা</label>
                        <input type="text" name="current_address" placeholder="আপনার বর্তমান ঠিকানা লিখুন">
                    </div>
                    <div class="field-group">
                        <label>৭. থানা</label>
                        <input type="text" name="thana" placeholder="থানার নাম লিখুন">
                    </div>
                    <div class="field-group">
                        <label>৮. ওয়ার্ড নম্বর</label>
                        <input type="text" name="ward_number" placeholder="ওয়ার্ড নম্বর লিখুন">
                    </div>
                </div>
            </div>

            <!-- SECTION 2: Business Profile Portfolio -->
            <div class="section-card">
                <div>
                    <div class="card-title">🏪 ২. ব্যবসায়িক তথ্য</div>
                    <div class="field-group">
                        <label>৯. দোকানের নাম <span>*</span></label>
                        <input type="text" name="shop_name" placeholder="দোকানের নাম লিখুন" required>
                    </div>
                    <div class="field-group">
                        <label>১০. দোকানের পূর্ণ ঠিকানা <span>*</span></label>
                        <input type="text" name="shop_address" placeholder="দোকানের পূর্ণ ঠিকানা লিখুন" required>
                    </div>
                    <div class="field-group">
                        <label>১১. Google Maps লোকেশন (লিংক)</label>
                        <input type="text" name="google_maps_link" placeholder="https://maps.google.com/...">
                    </div>
                    <div class="field-group">
                        <label>১২. ব্যবসার ধরন (একাধিক নির্বাচন করুন)</label>
                        <div class="checkbox-grid">
                            <div class="check-item"><input type="checkbox" name="biz_type" value="মোবাইল রিচার্জ"> মোবাইল রিচার্জ</div>
                            <div class="check-item"><input type="checkbox" name="biz_type" value="বিকাশ"> বিকাশ</div>
                            <div class="check-item"><input type="checkbox" name="biz_type" value="নগদ"> নগদ</div>
                            <div class="check-item"><input type="checkbox" name="biz_type" value="রকেট"> রকেট</div>
                            <div class="check-item"><input type="checkbox" name="biz_type" value="উপায়"> উপায়</div>
                            <div class="check-item"><input type="checkbox" name="biz_type" value="সিম বিক্রয়"> সিম বিক্রয়</div>
                            <div class="check-item"><input type="checkbox" name="biz_type" value="মোবাইল এক্সেসরিজ"> মোবাইল পার্টস</div>
                            <div class="check-item"><input type="checkbox" name="biz_type" value="ফটোকপি ও প্রিন্ট"> ফটোকপি/প্রিন্ট</div>
