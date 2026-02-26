<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nursing Exam Prep - 300 Questions</title>
    <style>
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background-color: #f4f7f6; color: #333; padding: 20px; }
        .container { max-width: 800px; margin: 0 auto; background: #fff; padding: 25px; border-radius: 12px; box-shadow: 0 5px 15px rgba(0,0,0,0.1); }
        .stats-bar { display: flex; justify-content: space-between; background: #3498db; color: white; padding: 15px; border-radius: 8px; margin-bottom: 20px; position: sticky; top: 10px; z-index: 1000; font-weight: bold; }
        .question-card { border-left: 5px solid #3498db; background: #fafafa; padding: 20px; margin-bottom: 20px; border-radius: 4px; border-top: 1px solid #eee; border-right: 1px solid #eee; border-bottom: 1px solid #eee; }
        .question-text { font-size: 1.1rem; font-weight: 600; margin-bottom: 15px; white-space: pre-wrap; }
        .option { display: block; padding: 12px; margin-bottom: 8px; border: 1px solid #ccc; border-radius: 5px; cursor: pointer; background: #fff; transition: 0.2s; }
        .option:hover { background: #f0f0f0; }
        .correct { background-color: #d4edda !important; border-color: #28a745 !important; color: #155724; font-weight: bold; }
        .wrong { background-color: #f8d7da !important; border-color: #dc3545 !important; color: #721c24; }
        .disabled { pointer-events: none; }
        .btn-refresh { display: block; width: 100%; padding: 15px; background: #27ae60; color: white; border: none; border-radius: 8px; font-size: 1.1rem; cursor: pointer; margin-top: 20px; font-weight: bold; }
    </style>
</head>
<body>

<div class="container">
    <h1 style="text-align:center;">Nursing Mastery Quiz (300 Qs)</h1>
    <div class="stats-bar">
        <span>Questions Answered: <span id="answered-count">0</span> / 30</span>
        <span>Score: <span id="score">0</span></span>
    </div>

    <div id="quiz-container"></div>

    <button class="btn-refresh" onclick="loadNewSet()">Load 30 Different Questions</button>
</div>

<script>
// FULL 300 QUESTION DATABASE
const masterBank = [
    {q:"1. A 12-year-old boy in respiratory arrest due to drowning. What is the major complication if treated quickly?", opts:["A. Sepsis","B. Alkalosis","C. Acidosis","D. Hypothermia"], a:2},
    {q:"2. ABG Result: PH 7.16, PCO2 10.66, HCO3 24. Interpretation?", opts:["A. Metabolic acidosis","B. Metabolic alkalosis","C. Respiratory acidosis","D. Respiratory alkalosis"], a:2},
    {q:"3. Gastric suction can cause:", opts:["A. Metabolic acidosis","B. Respiratory acidosis","C. Metabolic alkalosis","D. Respiratory alkalosis"], a:2},
    {q:"4. ABG: Low PH, High PCO2, Normal HCO3:", opts:["A. Compensated respiratory acidosis","B. Uncompensated respiratory acidosis","C. Metabolic acidosis","D. Metabolic alkalosis"], a:1},
    {q:"5. Patient with ABG PH 7.33, HCO3 30, PCO2 50:", opts:["A. Compensate respiratory","B. Compensate metabolic","C. Uncompensated respiratory","D. Uncompensated metabolic"], a:0},
    {q:"6. Ileostomy patient risk for which imbalance?", opts:["A. Respiratory acidosis","B. Metabolic acidosis","C. Metabolic alkalosis","D. Respiratory alkalosis"], a:1},
    {q:"7. Cushing syndrome on adrenal corticoid hormones. PH 7.2. Expect:", opts:["A. Respiratory alkalosis","B. Respiratory acidosis","C. Metabolic alkalosis","D. Metabolic acidosis"], a:3},
    {q:"8. ABG: PH 7.20, PCO2 35. Interpretation?", opts:["A. Respiratory alkalosis","B. Metabolic acidosis","C. Respiratory acidosis","D. Metabolic alkalosis"], a:1},
    {q:"9. Panic attack patient: PH 7.53, HCO3 22, PCO2 27.", opts:["A. Metabolic acidosis","B. Metabolic alkalosis","C. Respiratory acidosis","D. Respiratory alkalosis"], a:3},
    {q:"10. Highest value element in Lactated Ringer's?", opts:["A. Calcium","B. Sodium","C. Potassium","D. Magnesium"], a:1},
    {q:"11. Ringer Lactate type:", opts:["A. Hypotonic","B. Hypertonic","C. Isotonic","D. Hyper alimentation"], a:2},
    {q:"12. D5NS is an example of:", opts:["A. hyper alimentation","B. hypertonic","C. hypotonic","D. isotonic"], a:1},
    {q:"13. Best solution for 13yo with vomiting and diarrhea needing hypotonic fluid:", opts:["A. 0.9% saline","B. Lactated ringers","C. 10% dextrose in water","D. 0.45% sodium chloride"], a:3},
    {q:"14. CPR on infant, second rescuer appears. Next step?", opts:["A. Transport","B. Switch when tired","C. Ratio 15:2","D. Ratio 30:2"], a:2},
    {q:"15. First concern at burn scene?", opts:["A. Safety","B. Breathing","C. Call EMS","D. Cool burn"], a:0},
    {q:"16. Pulse site for 5-year-old in CPR?", opts:["A. Femoral","B. Carotid","C. Radial","D. Brachial"], a:1},
    {q:"17. Pulse site for infant under 1 year?", opts:["A. Carotid","B. Popliteal","C. Radial","D. Brachial"], a:3},
    {q:"18. Transporting patient with chest tube. Placement?", opts:["A. On stretcher upright","B. On side","C. On IV pole","D. Below level of chest"], a:3},
    {q:"19. Chest tube drainage 200ml dark red. Report finding?", opts:["A. Dark red color","B. Urine output","C. Oxygen saturation","D. Drainage volume"], a:3},
    {q:"20. Chest tube falls out. Initial intervention?", opts:["A. Reinsert","B. Occlusive dressing","C. Place in water","D. 10L Oxygen"], a:1},
    {q:"21. Chest tube disconnects from drainage system. Action?", opts:["A. Sterile water immersion","B. Raise tube","C. Clamp","D. Pressure dressing"], a:0},
    {q:"22. Ensure functioning water seal:", opts:["A. Intermittent bubbling","B. Flush with NSS","C. Lateral position","D. Strip tube"], a:0},
    {q:"23. Fluctuation (tidaling) in water seal means:", opts:["A. Obstruction","B. Emphysema","C. Functioning properly","D. Leak"], a:2},
    {q:"24. MD removing chest tube. Patient does:", opts:["A. Valsalva","B. Leopold","C. Physio","D. Huff cough"], a:0},
    {q:"25. TB diagnosis. Diminished breath sounds, crackles. Precaution?", opts:["A. Droplet","B. Contact","C. Airborne"], a:2},
    {q:"26. Putting on PPE sequence (Droplet):", opts:["A. Mask, Gown, Eye, Gloves","B. Gown, Mask, Eye, Gloves","C. Eye, Gloves, Mask, Gown"], a:1},
    {q:"27. Removing PPE sequence:", opts:["A. Gloves, Eye, Gown, Mask","B. Gown, Mask, Eye, Gloves","C. Mask, Gown, Eye, Gloves"], a:0},
    {q:"28. Streptococcal meningitis precaution?", opts:["A. Droplet","B. Contact","C. Airborne","D. Standard"], a:0},
    {q:"29. Meningococcal infection precaution?", opts:["A. Droplet","B. Contact","C. Airborne","D. Standard"], a:0},
    {q:"30. C. Difficile diarrhea precaution?", opts:["A. Airborne","B. Contact","C. Droplet"], a:1},
    {q:"31. Post-op wound infection prevention:", opts:["A. Pain assess","B. Hand washing","C. Ambulation"], a:1},
    {q:"32. MRSA in wound. Action?", opts:["A. Clean 3x","B. Discard bags","C. Gloves and gown for entry"], a:2},
    {q:"33. Asepsis hand washing:", opts:["A. Hot water","B. Circular motion","C. Hands lower than elbows"], a:2},
    {q:"34. RSV in 8-month-old child precaution?", opts:["A. Contact","B. Airborne","C. Standard","D. Droplet"], a:0},
    {q:"35. Chicken pox (fluid filled rash) diagnosis name?", opts:["A. German measles","B. Chicken pox","C. Measles"], a:1},
    {q:"36. Measles (Rubella) airborne precaution needs:", opts:["A. Gloves","B. Gowns","C. Masks","D. Shields"], a:2},
    {q:"37. MRSA PICC line home care first step?", opts:["A. Shake hand","B. Perform hand hygiene","C. Consent"], a:1},
    {q:"38. Bacterial meningitis symptoms (photophobia, fever). Isolation?", opts:["A. Airborne","B. Contact","C. Droplet"], a:2},
    {q:"39. Diphtheria precaution?", opts:["A. Airborne","B. Contact","C. Droplet"], a:2},
    {q:"40. Colostomy itching, red rash with white patches. Cause?", opts:["A. Not changing pouch","B. Candidiasis","C. Dehydration"], a:1},
    {q:"41. Vaginal infection, yellowish frothy discharge:", opts:["A. Candidiasis","B. Trichomoniasis","C. Bacterial vaginosis"], a:1},
    {q:"42. Weight loss, night sweats, productive cough. Isolation for?", opts:["A. Influenza","B. Pertussis","C. Pulmonary TB"], a:2},
    {q:"43. Definitive TB test?", opts:["A. X-ray","B. Mantoux","C. Sputum culture"], a:2},
    {q:"44. Neck stiffness, vomiting, fever. Diagnostic intervention?", opts:["A. Stool","B. Lumbar puncture","C. CBC"], a:1},
    {q:"45. Acute Influenza isolation:", opts:["A. Reverse","B. Contact","C. Respiratory/Droplet"], a:2},
    {q:"46. Hepatitis A precaution:", opts:["A. Gown","B. Gloves for direct care","C. Mask"], a:1},
    {q:"47. Ebola transmission mode:", opts:["A. Vector","B. Airborne","C. Direct contact"], a:2},
    {q:"48. N95 mask for TB breaks chain at:", opts:["A. Portal of entry","B. Portal of exit","C. Reservoir"], a:0},
    {q:"49. TB discharge priority:", opts:["A. Protein diet","B. Rest","C. Dispose sputum correctly"], a:2},
    {q:"50. Primary level of prevention example:", opts:["A. Treat disease","B. Prevent illness occurring","C. Restore function"], a:1},
    {q:"51. Sneeze on sterile field action:", opts:["A. New sterile field","B. Put on mask","C. Continue"], a:0},
    {q:"52. Most effective nosocomial prevention:", opts:["A. Hand washing","B. Gloves","C. Broad antibiotics"], a:0},
    {q:"53. Post-thyroidectomy BP 90/60, HR 108. Action?", opts:["A. Recheck","B. Fluids","C. Check dressing back of neck"], a:2},
    {q:"54. Thyroidectomy complication:", opts:["A. Distension","B. Bleeding","C. Vocal cord injury"], a:1},
    {q:"55. Multinodular goitre treatment:", opts:["A. Iodine","B. Hormone","C. Surgical resection"], a:2},
    {q:"56. Post-thyroidectomy tetany suspected. Cause?", opts:["A. Hypokalemia","B. Hypocalcemia","C. Hyponatremia"], a:1},
    {q:"57. Positive Chvostek's sign:", opts:["A. Hypocalcemia","B. Hyponatremia","C. Hypokalemia"], a:0},
    {q:"58. Bleeding after thyroidectomy usually found:", opts:["A. Stool","B. Vomitus","C. Back of neck"], a:2},
    {q:"59. Post-thyroidectomy restlessness goal:", opts:["A. Monitor storm","B. Assess vocal fold","C. Monitor swelling"], a:2},
    {q:"60. Organ most sensitive to radioactive iodine:", opts:["A. Brain","B. Lungs","C. Thyroid"], a:2},
    {q:"61. Med contributing to decreased bone density:", opts:["A. Statins","B. Synthetic thyroid hormones","C. Anti-hypertensive"], a:1},
    {q:"62. Subtotal thyroidectomy tetany symptom:", opts:["A. Tingling fingers","B. Pain in feet","C. Bleeding"], a:0},
    {q:"63. TSH 0.12, Free T4 210. Suggests:", opts:["A. Thyroidectomy","B. Adrenalectomy"], a:0},
    {q:"64. Tonsillectomy recommended if:", opts:["A. Snoring","B. 3x bacterial tonsillitis/year","C. Viral tonsillitis"], a:1},
    {q:"65. Post-tonsillectomy food:", opts:["A. Chips","B. Mashed potatoes","C. Tomato salad"], a:1},
    {q:"66. Post-tonsillectomy care action:", opts:["A. Coughing","B. Observe hemorrhage","C. Suction"], a:1},
    {q:"67. Post-tonsillectomy vomiting bright red blood:", opts:["A. Notify MD","B. Turn to side","C. NPO"], a:1},
    {q:"68. Frequent swallowing post-tonsillectomy means:", opts:["A. Appetite","B. Pain","C. Bleeding"], a:2},
    {q:"69. Appendicitis risk if giving laxative:", opts:["A. Pain","B. Rupture","C. Diarrhea"], a:1},
    {q:"70. Appendicitis pain relief position:", opts:["A. Prone","B. Flexing right knee","C. Left side"], a:1},
    {q:"71. Palpate RLQ, pain in RLQ when released (rebound):", opts:["A. McBurney","B. Rovsing's","C. Rebound tenderness"], a:2},
    {q:"72. Palpate LLQ, pain in RLQ:", opts:["A. McBurney","B. Rovsing's","C. Obturator"], a:1},
    {q:"73. MI medication to dissolve thrombus:", opts:["A. Heparin","B. Warfarin","C. Streptokinase","D. Aspirin"], a:2},
    {q:"74. Nitroglycerin sublingual route:", opts:["A. Nose","B. Eyelid","C. Under tongue"], a:2},
    {q:"75. Throbbing pain in casted leg. First action:", opts:["A. Remove cast","B. Notify MD","C. Assess pedal pulse"], a:2},
    {q:"76. Red tongue, loss of papillae, Vitamin B12 deficiency test:", opts:["A. Schilling","B. Erythropoietin","C. Vitamin B12 levels"], a:2},
    {q:"77. Atypical antipsychotic example:", opts:["A. Haloperidol","B. Clozapine","C. Thioridazine"], a:1},
    {q:"78. Paracetamol 1g ordered, 250mg tabs available. Give:", opts:["A. 2 tabs","B. 4 tabs","C. 6 tabs"], a:1},
    {q:"79. Order 0.25mg, Available 0.125mg. Give:", opts:["A. 1 tab","B. 2 tabs","C. 1/2 tab"], a:1},
    {q:"80. Schizophrenia neurotransmitter excess:", opts:["A. Serotonin","B. Dopamine","C. Glutamate"], a:1},
    {q:"81. Morphine OD. Administer:", opts:["A. Flumazenil","B. Naloxone","C. Versed"], a:1},
    {q:"82. Digoxin withheld if:", opts:["A. Tachycardia","B. Bradycardia","C. Hypertension"], a:1},
    {q:"83. Atropine increases:", opts:["A. Heart rate","B. Respiratory rate"], a:0},
    {q:"84. Morphine side effect:", opts:["A. Tachycardia","B. Bradypnea","C. Hypertension"], a:1},
    {q:"85. Magnesium sulfate monitoring:", opts:["A. Temp","B. Respiratory rate","C. Heart rate"], a:1},
    {q:"86. Nerve gas exposure treatment:", opts:["A. Atropine","B. Adrenaline","C. Sodium nitrate"], a:0},
    {q:"87. Kayexalate (Sodium polystyrene) used for:", opts:["A. Low Sodium","B. High Potassium","C. Low Calcium"], a:1},
    {q:"88. Clomid ovulation drug risk:", opts:["A. Multiple pregnancies","B. Birth defects","C. Month supply"], a:0},
    {q:"89. Lithium toxicity (Nystagmus, oliguria):", opts:["A. Mild","B. Severe","C. Moderate"], a:1},
    {q:"90. Aspirin in MI purpose:", opts:["A. Break thrombus","B. Decrease platelet plugs","C. Vitamin K"], a:1},
    {q:"91. Oral contraceptive contraindication:", opts:["A. Menorrhagia","B. Thrombophlebitis","C. Dysmenorrhea"], a:1},
    {q:"92. Febrile convulsion home care safe med:", opts:["A. Antibiotic","B. Antipyretic","C. Antiemetic"], a:1},
    {q:"93. Otic route is for:", opts:["A. Nasal","B. Eye","C. Ear"], a:2},
    {q:"94. Theo-dur administration:", opts:["A. Empty stomach","B. With milk/crackers","C. 12 hrs apart"], a:1},
    {q:"95. Vitamin for wound healing:", opts:["A. Vit A","B. Vit C","C. Vit D"], a:1},
    {q:"96. Vitamin to decrease neural tube defects:", opts:["A. Vit A","B. Folic Acid","C. Vit K"], a:1},
    {q:"97. Digoxin level 2.6 (Normal 0.8-2). Action:", opts:["A. Notify MD","B. Give dose","C. Recheck vitals"], a:0},
    {q:"98. Order 300mg, Available 900mg/6ml. Give:", opts:["A. 1ml","B. 2ml","C. 4ml"], a:1},
    {q:"99. 1500ml over 12 hours. Rate:", opts:["A. 75ml/hr","B. 100ml/hr","C. 125ml/hr"], a:2},
    {q:"100. Bradycardia IV drug:", opts:["A. Digoxin","B. Atropine","C. Anticoagulant"], a:1},
    {q:"101. Diazepam OD intervention:", opts:["A. Naloxone","B. Activated charcoal","C. Magnesium"], a:1},
    {q:"102. Avoid hot weather/excessive sweating with:", opts:["A. Diazepam","B. Lithium carbonate","C. Haloperidol"], a:1},
    {q:"103. MAOI diet avoid:", opts:["A. Caffeine","B. Tyramine","C. Alcohol"], a:1},
    {q:"104. Cerebral edema med after craniotomy:", opts:["A. Steroids","B. Diuretics","C. Antihypertensive"], a:1},
    {q:"105. MI confirm diagnosis test:", opts:["A. Troponin","B. Echo","C. ECG"], a:0},
    {q:"106. Mission statement example:", opts:["A. Vision","B. Highest level specialized healthcare","C. Values"], a:1},
    {q:"107. CPR leadership style:", opts:["A. Autocratic","B. Democratic","C. Laissez-faire"], a:0},
    {q:"108. Democratic leadership limitation:", opts:["A. Emergency situations","B. Collaboration","C. Incompetent personnel"], a:0},
    {q:"109. Code Red (Disaster) plan priority:", opts:["A. Staff orientation","B. Patient relocation","C. Infection control"], a:1},
    {q:"110. Narcotic count mismatch. Action:", opts:["A. Notify supervisor","B. Write on sheet","C. Identify last nurse"], a:0},
    {q:"111. Clinical operational plan top priority:", opts:["A. Infection control","B. Safe patient care","C. Quality projects"], a:1},
    {q:"112. Pilgrim vaccine Haji season:", opts:["A. Meningitis","B. TB","C. Polio"], a:0},
    {q:"113. Adolescents health concern reason:", opts:["A. Risky behaviors","B. Health issues","C. Transition period"], a:0},
    {q:"114. Fracture after fall report:", opts:["A. Kardex","B. Incident report","C. Shift report"], a:1},
    {q:"115. Hand tremor, polyuria, diarrhea on Lithium. Action:", opts:["A. Give diuretics","B. Withhold Lithium","C. Call MD"], a:1},
{q:"116. A patient with a head injury has a Glasgow Coma Scale (GCS) of 7. What is the priority?", opts:["A. Monitor vitals","B. Protect airway/Intubate","C. Check pupils","D. Assess limb movement"], a:1},
    {q:"117. Triage: A patient with a sucking chest wound is categorized as:", opts:["A. Green (Minimal)","B. Yellow (Delayed)","C. Red (Immediate)","D. Black (Expectant)"], a:2},
    {q:"118. Rule of Nines: An adult with burns to the entire right arm and the chest/abdomen. Percentage?", opts:["A. 18%","B. 27%","C. 36%","D. 9%"], a:1},
    {q:"119. Treatment for a conscious choking infant:", opts:["A. Abdominal thrusts","B. 5 back blows and 5 chest thrusts","C. Blind finger sweep","D. CPR"], a:1},
    {q:"120. Patient with 'worst headache of my life' and neck stiffness. Suspect:", opts:["A. Migraine","B. Subarachnoid hemorrhage","C. Stroke","D. Meningitis"], a:1},
    {q:"121. Best position for a patient in hypovolemic shock?", opts:["A. High Fowlers","B. Trendelenburg (Modified)","C. Prone","D. Left Lateral"], a:1},
    {q:"122. Antidote for Heparin:", opts:["A. Vitamin K","B. Protamine Sulfate","C. Glucagon","D. Acetylcysteine"], a:1},
    {q:"123. Antidote for Warfarin (Coumadin):", opts:["A. Vitamin K","B. Protamine Sulfate","C. Narcan","D. Iron"], a:0},
    {q:"124. Pregnant woman at 36 weeks with painless bright red bleeding. Suspect:", opts:["A. Abruptio placentae","B. Placenta previa","C. Labor","D. Ruptured uterus"], a:1},
    {q:"125. Pregnant woman with board-like abdomen and severe pain. Suspect:", opts:["A. Placenta previa","B. Abruptio placentae","C. Pre-eclampsia","D. Ectopic pregnancy"], a:1},
    {q:"126. Fetal Heart Rate (FHR) drops at the end of a contraction. This is:", opts:["A. Early deceleration","B. Variable deceleration","C. Late deceleration","D. Acceleration"], a:2},
    {q:"127. Intervention for Late Decelerations:", opts:["A. Increase Oxytocin","B. Position on left side, O2, Stop Oxytocin","C. Prepare for discharge","D. Check temperature"], a:1},
    {q:"128. First sign of Magnesium Sulfate toxicity:", opts:["A. Hypertension","B. Loss of deep tendon reflexes","C. Tachycardia","D. Increased urine output"], a:1},
    {q:"129. Postpartum hemorrhage is defined as blood loss greater than:", opts:["A. 100ml","B. 250ml","C. 500ml (Vaginal)","D. 300ml"], a:2},
    {q:"130. APGAR score: Blue pale, HR 90, No grimace, Limp, Slow/Irregular cry. Score?", opts:["A. 2","B. 4","C. 6","D. 8"], a:0},
    {q:"131. Normal umbilical cord contains:", opts:["A. 1 artery, 1 vein","B. 2 arteries, 1 vein","C. 2 veins, 1 artery","D. 2 arteries, 2 veins"], a:1},
    {q:"132. Phototherapy for jaundice. Priority care:", opts:["A. Keep eyes and genitals covered","B. Apply lotion to skin","C. Limit fluid intake","D. Keep baby dressed"], a:0},
    {q:"133. Celiac disease diet should exclude:", opts:["A. Rice","B. Corn","C. Wheat/Gluten","D. Potatoes"], a:2},
    {q:"134. Child with 'barking' cough and stridor. Suspect:", opts:["A. Asthma","B. Croup (Laryngotracheobronchitis)","C. Pneumonia","D. Cystic Fibrosis"], a:1},
    {q:"135. Pyloric stenosis characteristic symptom:", opts:["A. Steatorrhea","B. Projectile vomiting","C. Currant jelly stool","D. Ribbon-like stool"], a:1},
    {q:"136. Hirschsprung disease characteristic symptom:", opts:["A. Projectile vomiting","B. Ribbon-like, foul-smelling stool","C. Bloody stool","D. Diarrhea"], a:1},
    {q:"137. Intussusception characteristic stool:", opts:["A. Hard and dry","B. Currant jelly-like stool","C. Green stool","D. Clay colored"], a:1},
    {q:"138. Epiglottitis—What should the nurse NEVER do?", opts:["A. Give O2","B. Use a tongue blade to examine throat","C. Keep child calm","D. Position upright"], a:1},
    {q:"139. Sickle cell crisis priority:", opts:["A. Exercise","B. Hydration and Oxygen","C. Cold compresses","D. Aspirin"], a:1},
    {q:"140. Child with pinworms. How is it diagnosed?", opts:["A. Blood test","B. Tape test in the morning","C. X-ray","D. Stool culture"], a:1},
    {q:"141. Normal Potassium (K+) level:", opts:["A. 1.5 - 2.5","B. 3.5 - 5.0","C. 8.5 - 10.5","D. 135 - 145"], a:1},
    {q:"142. Patient with peaked T-waves on ECG. Suspect:", opts:["A. Hypokalemia","B. Hyperkalemia","C. Hyponatremia","D. Hypocalcemia"], a:1},
    {q:"143. Trousseau’s sign (carpal spasm with BP cuff) indicates:", opts:["A. Hypercalcemia","B. Hypocalcemia","C. Hyperkalemia","D. Hypokalemia"], a:1},
    {q:"144. Chronic Renal Failure diet:", opts:["A. High protein, high salt","B. Low protein, low potassium, low sodium","C. High potassium","D. High phosphorus"], a:1},
    {q:"145. Major complication of Peritoneal Dialysis:", opts:["A. Hypertension","B. Peritonitis","C. Weight loss","D. Diarrhea"], a:1},
    {q:"146. TURP patient with continuous bladder irrigation. Urine is bright red with clots. Action?", opts:["A. Stop the irrigation","B. Increase the flow rate","C. Notify MD immediately","D. Slow the irrigation"], a:1},
    {q:"147. Risk factor for Bladder Cancer:", opts:["A. High fat diet","B. Smoking","C. Caffeine","D. Exercise"], a:1},
    {q:"148. Nephrotic Syndrome characteristic finding:", opts:["A. Hematuria","B. Massive Proteinuria and Edema","C. Hypotension","D. Weight loss"], a:1},
    {q:"149. Glomerulonephritis common cause:", opts:["A. Viral infection","B. Recent Strep throat infection","C. UTI","D. Kidney stones"], a:1},
    {q:"150. Colonoscopy prep instruction:", opts:["A. Eat a heavy meal","B. Liquid diet 24-48 hours before","C. No laxatives","D. Bed rest"], a:1},
    {q:"151. Dumping Syndrome prevention:", opts:["A. Drink fluids with meals","B. Lie down after eating","C. Eat high sugar foods","D. Eat large meals"], a:1},
    {q:"152. Cirrhosis—Lactulose is given to:", opts:["A. Treat constipation","B. Lower ammonia levels","C. Increase glucose","D. Stop bleeding"], a:1},
    {q:"153. Asterixis (flapping hand tremor) is seen in:", opts:["A. Pancreatitis","B. Hepatic Encephalopathy","C. Appendicitis","D. Cholecystitis"], a:1},
    {q:"154. Acute Pancreatitis pain location:", opts:["A. RLQ","B. Epigastric radiating to back","C. LLQ","D. Right shoulder"], a:1},
    {q:"155. Cholecystitis (Gallbladder) pain often triggered by:", opts:["A. High protein meal","B. High fat meal","C. Fasting","D. Exercise"], a:1},
    {q:"156. Insulin type that can be given IV:", opts:["A. NPH","B. Regular","C. Lantus","D. Humalog"], a:1},
    {q:"157. Hypoglycemia symptoms:", opts:["A. Fruity breath, thirst","B. Shakiness, sweating, confusion","C. Dry skin, hot","D. High urine output"], a:1},
    {q:"158. DKA (Diabetic Ketoacidosis) breathing pattern:", opts:["A. Cheyne-Stokes","B. Kussmaul respirations","C. Bradypnea","D. Apnea"], a:1},
    {q:"159. Diabetes Insipidus sign:", opts:["A. Fluid retention","B. Massive polyuria and low specific gravity","C. High blood sugar","D. Weight gain"], a:1},
    {q:"160. SIADH (Syndrome of Inappropriate ADH) finding:", opts:["A. Dilutional hyponatremia","B. Dehydration","C. Polyuria","D. Hypernatremia"], a:0},
    {q:"161. Myxedema Coma is a complication of severe:", opts:["A. Hyperthyroidism","B. Hypothyroidism","C. Hyperparathyroidism","D. Diabetes"], a:1},
    {q:"162. Graves' Disease (Hyperthyroidism) symptom:", opts:["A. Weight gain","B. Exophthalmos (bulging eyes)","C. Cold intolerance","D. Bradycardia"], a:1},
    {q:"163. Addison’s Disease skin characteristic:", opts:["A. Pale","B. Bronze/Hyperpigmentation","C. Jaundice","D. Cyanosis"], a:1},
    {q:"164. Cushing’s Syndrome appearance:", opts:["A. Very thin","B. Moon face and Buffalo hump","C. Bronze skin","D. Sunken eyes"], a:1},
    {q:"165. Hip replacement—avoid which movement?", opts:["A. Abduction","B. Adduction (crossing legs)","C. Elevation","D. Flexion less than 90 degrees"], a:1},
    {q:"166. Osteoporosis prevention:", opts:["A. Bed rest","B. Weight-bearing exercise and Calcium","C. High fat diet","D. Swimming only"], a:1},
    {q:"167. Gout diet avoid:", opts:["A. Dairy","B. Purine-rich foods (Organ meats/Sardines)","C. Fruits","D. Bread"], a:1},
    {q:"168. Parkinson's Disease cardinal signs:", opts:["A. Fever and rash","B. Tremor, Rigidity, Bradykinesia","C. Muscle wasting","D. Sudden blindness"], a:1},
    {q:"169. Myasthenia Gravis—Priority assessment:", opts:["A. Mobility","B. Respiratory status and Swallowing","C. Hearing","D. Vision"], a:1},
    {q:"170. Multiple Sclerosis (MS) pathology:", opts:["A. Loss of dopamine","B. Demyelination of neurons","C. Acetylcholine deficiency","D. High ICP"], a:1},
    {q:"171. Increased ICP (Intracranial Pressure) early sign:", opts:["A. Fixed pupils","B. Change in Level of Consciousness (LOC)","C. Cushing's Triad","D. Posturing"], a:1},
    {q:"172. Cushing's Triad (Late sign of ICP):", opts:["A. Tachycardia, Hypotension, Tachypnea","B. Bradycardia, Hypertension, Irregular breathing","C. Fever, Chills, Pain","D. Nausea, Vomiting, Headache"], a:1},
    {q:"173. Autonomic Dysreflexia (SCI above T6)—First action?", opts:["A. Give meds","B. Raise Head of Bed to 90 degrees","C. Catheterize","D. Call MD"], a:1},
    {q:"174. Left-sided Heart Failure symptom:", opts:["A. Peripheral edema","B. Pulmonary congestion (Crackles)","C. Jugular Venous Distension","D. Liver enlargement"], a:1},
    {q:"175. Right-sided Heart Failure symptom:", opts:["A. Dyspnea","B. Dependent edema and JVD","C. Cough","D. Orthopnea"], a:1},
    {q:"176. Angina pectoris vs MI—Angina is usually relieved by:", opts:["A. Exercise","B. Rest and Nitroglycerin","C. Morphine only","D. Oxygen only"], a:1},
    {q:"177. Pericarditis classic sign:", opts:["A. Heart murmur","B. Pericardial friction rub","C. Bradycardia","D. Hypotension"], a:1},
    {q:"178. Peripheral Arterial Disease (PAD) pain:", opts:["A. Relieved by elevation","B. Intermittent Claudication (pain when walking)","C. Constant dull ache","D. Swelling"], a:1},
    {q:"179. Deep Vein Thrombosis (DVT) prevention:", opts:["A. Massage legs","B. Early ambulation and compression stockings","C. Bed rest","D. High Vitamin K diet"], a:1},
    {q:"180. COPD Oxygen therapy rule:", opts:["A. High flow (10L)","B. Low flow (1-2L)","C. No oxygen","D. 100% via non-rebreather"], a:1},
    {q:"181. Pulmonary Embolism (PE) sudden symptom:", opts:["A. Fever","B. Sudden chest pain and dyspnea","C. Productive cough","D. Bradycardia"], a:1},
    {q:"182. Asthma rescue inhaler:", opts:["A. Salmeterol","B. Albuterol","C. Fluticasone","D. Tiotropium"], a:1},
    {q:"183. Emphysema 'Pink Puffer' look:", opts:["A. Cyanotic blue","B. Barrel chest and pursed-lip breathing","C. Massive obesity","D. Productive cough"], a:1},
    {q:"184. Pneumothorax—Tracheal deviation to the unaffected side is:", opts:["A. Normal","B. Tension Pneumothorax (Emergency)","C. Improving condition","D. Resolved"], a:1},
    {q:"185. Standard size of an IV catheter for blood transfusion:", opts:["A. 24 gauge","B. 18-20 gauge","C. 26 gauge","D. 22 gauge"], a:1},
    {q:"186. Blood transfusion—Must be started within how many minutes of leaving lab?", opts:["A. 15 mins","B. 30 mins","C. 60 mins","D. 2 hours"], a:1},
    {q:"187. Hemolytic reaction to blood—First action:", opts:["A. Slow the rate","B. Stop the infusion immediately","C. Give Benadryl","D. Call MD"], a:1},
    {q:"188. Gastric ulcer pain occurs:", opts:["A. 30-60 mins after a meal","B. 2-3 hours after a meal","C. Only at night","D. On an empty stomach"], a:0},
    {q:"189. Duodenal ulcer pain is relieved by:", opts:["A. Exercise","B. Eating food","C. Vomiting","D. Caffeine"], a:1},
    {q:"190. Hiatal hernia teaching:", opts:["A. Lie down after meals","B. Small frequent meals, sit up after eating","C. Eat spicy foods","D. Wear tight girdles"], a:1},
    {q:"191. Total Parenteral Nutrition (TPN) must be changed every:", opts:["A. 12 hours","B. 24 hours","C. 48 hours","D. 72 hours"], a:1},
    {q:"192. If TPN bag is empty and new bag not ready, hang:", opts:["A. Normal Saline","B. 10% Dextrose in water (D10W)","C. Lactated Ringers","D. Sterile water"], a:1},
    {q:"193. Burn patient—Fluid resuscitation phase (first 24h) priority:", opts:["A. Nutrition","B. Fluid volume/Preventing shock","C. Infection","D. Physical therapy"], a:1},
    {q:"194. Cataract—Main symptom:", opts:["A. Eye pain","B. Blurry/Cloudy vision","C. Loss of peripheral vision","D. Halos around lights"], a:1},
    {q:"195. Glaucoma—Main symptom:", opts:["A. Cloudy lens","B. Loss of peripheral vision (Tunnel vision)","C. Red eyes","D. Double vision"], a:1},
    {q:"196. Retinal Detachment classic sign:", opts:["A. Pain","B. Curtain falling over vision/Floaters","C. Yellow discharge","D. Extreme itching"], a:1},
    {q:"197. Standard position for Lumbar Puncture:", opts:["A. Prone","B. Lateral side-lying with knees to chest (Fetal)","C. Sitting upright","D. Supine"], a:1},
    {q:"198. Position after Lumbar Puncture:", opts:["A. High Fowlers","B. Flat (Supine) for 4-12 hours","C. Right side","D. Ambulate"], a:1},
    {q:"199. Chemotherapy patient with low WBC (Neutropenia). Avoid:", opts:["A. Cooked meat","B. Fresh flowers and raw fruits/veggies","C. Bottled water","D. Rest"], a:1},
    {q:"200. Thrombocytopenia (Low platelets)—Priority:", opts:["A. Infection","B. Bleeding precautions","C. Skin breakdown","D. Nutrition"], a:1},
    {q:"201. Schizophrenia—Hearing voices that others don't hear is:", opts:["A. Delusion","B. Hallucination","C. Illusion","D. Paranoia"], a:1},
    {q:"202. Schizophrenia—Believing you are the King of England is:", opts:["A. Hallucination","B. Delusion (Grandeur)","C. Anxiety","D. Depression"], a:1},
    {q:"203. Lithium therapeutic range:", opts:["A. 0.1 - 0.5","B. 0.6 - 1.2","C. 2.0 - 3.0","D. 5.0 - 10.0"], a:1},
    {q:"204. Suicidal patient—Most important question:", opts:["A. Why are you sad?","B. Do you have a plan?","C. When did this start?","D. Do you like the hospital?"], a:1},
    {q:"205. Alcohol Withdrawal—Most dangerous complication:", opts:["A. Nausea","B. Delirium Tremens (DTs) / Seizures","C. Headache","D. Fatigue"], a:1},
    {q:"206. Anorexia Nervosa—Primary focus:", opts:["A. Exercise","B. Weight gain and electrolyte balance","C. Social skills","D. History taking"], a:1},
    {q:"207. Obsessive-Compulsive Disorder (OCD)—Initial goal:", opts:["A. Stop the ritual immediately","B. Allow time for rituals, then gradually decrease","C. Punish the behavior","D. Ignore the patient"], a:1},
    {q:"208. Therapeutic communication—Best response to 'I'm scared of surgery':", opts:["A. Don't worry, you'll be fine","B. The doctor is great","C. Tell me more about what scares you","D. Everyone is scared"], a:2},
    {q:"209. DNR (Do Not Resuscitate) means:", opts:["A. No care at all","B. No CPR or life-saving measures if heart stops","C. No medications","D. No food"], a:1},
    {q:"210. Informed consent is the responsibility of:", opts:["A. The Nurse","B. The Physician/Surgeon","C. The Hospital CEO","D. The Family"], a:1},
    {q:"211. Beneficence means:", opts:["A. Telling the truth","B. Doing good for the patient","C. Being fair","D. Keeping promises"], a:1},
    {q:"212. Non-maleficence means:", opts:["A. Giving medications","B. Doing no harm","C. Privacy","D. Justice"], a:1},
    {q:"213. Veracity means:", opts:["A. Faithfulness","B. Truth-telling","C. Independence","D. Safety"], a:1},
    {q:"214. Abandonment of care is a form of:", opts:["A. Battery","B. Negligence","C. Assault","D. Slander"], a:1},
    {q:"215. Restraining a patient without an order or clinical need is:", opts:["A. Assault","B. False Imprisonment","C. Malpractice","D. Libel"], a:1},
{q:"216. A patient is scheduled for a cholecystectomy. Which lab result is most important to report?", opts:["A. WBC 9,000","B. Hemoglobin 14","C. Platelets 40,000","D. Glucose 110"], a:2},
    {q:"217. Priority for a patient with a fractured femur:", opts:["A. Pain management","B. Assessment of pedal pulses and sensation","C. Cast care","D. Education"], a:1},
    {q:"218. Sign of fat embolism after long bone fracture:", opts:["A. Bradycardia","B. Petechiae on chest and dyspnea","C. Hypertension","D. Leg pain"], a:1},
    {q:"219. Post-op hip replacement: Which pillow placement is correct?", opts:["A. Under the knees","B. Between the legs (Abduction)","C. Under the head","D. No pillow"], a:1},
    {q:"220. Compartment syndrome first symptom:", opts:["A. Loss of pulse","B. Severe pain unrelieved by meds","C. Cool skin","D. Redness"], a:1},
    {q:"221. Cane walking: The cane should be held on which side?", opts:["A. The affected (weak) side","B. The unaffected (strong) side"], a:1},
    {q:"222. Going up stairs with crutches:", opts:["A. Lead with the good leg","B. Lead with the bad leg","C. Lead with crutches"], a:0},
    {q:"223. Going down stairs with crutches:", opts:["A. Lead with the good leg","B. Lead with the crutches and bad leg","C. Sit and slide"], a:1},
    {q:"224. Immediate action for an eviscerated wound (organs popping out):", opts:["A. Push organs back in","B. Cover with sterile saline-soaked gauze","C. Leave it open to air","D. Apply a tight binder"], a:1},
    {q:"225. Patient with a tracheostomy starts coughing up mucus. Action?", opts:["A. Notify MD","B. Suction the tracheostomy","C. Give oxygen","D. Remove the tube"], a:1},
    {q:"226. How long should you suction a patient?", opts:["A. 5 seconds","B. 10-15 seconds max","C. 30 seconds","D. 1 minute"], a:1},
    {q:"227. Before suctioning a patient, the nurse should:", opts:["A. Give a sedative","B. Hyper-oxygenate with 100% O2","C. Position prone","D. Check blood pressure"], a:1},
    {q:"228. NG tube placement verification (Gold Standard):", opts:["A. pH testing","B. X-ray","C. Air bolus","D. Looking at the tube"], a:1},
    {q:"229. NG tube pH of gastric contents should be:", opts:["A. 0 to 4","B. 7 to 8","C. 10 to 12"], a:0},
    {q:"230. Dumping syndrome diet:", opts:["A. High carb, high fluid","B. High protein, high fat, low carb, dry meals","C. Low fat, low protein"], a:1},
    {q:"231. Assessing a bruit or thrill in an AV fistula is for:", opts:["A. Infection","B. Patency (blood flow)","C. Blood pressure","D. Pain"], a:1},
    {q:"232. No BP or blood draws should be taken on an arm with:", opts:["A. A cast","B. An AV fistula/graft","C. A bruise","D. A tattoo"], a:1},
    {q:"233. Expected finding in a patient with emphysema:", opts:["A. Sunken chest","B. Barrel chest","C. Bradypnea","D. Low CO2"], a:1},
    {q:"234. Tuberculosis (TB) medication that turns urine orange:", opts:["A. Isoniazid","B. Rifampin","C. Ethambutol","D. Pyrazinamide"], a:1},
    {q:"235. Side effect of Isoniazid (INH):", opts:["A. Orange urine","B. Peripheral neuropathy (tingling)","C. Vision loss","D. Hearing loss"], a:1},
    {q:"236. Major adverse effect of Ethambutol:", opts:["A. Liver failure","B. Optic neuritis (vision changes)","C. Kidney stones","D. Diarrhea"], a:1},
    {q:"237. Early sign of hypoxia:", opts:["A. Cyanosis","B. Restlessness and tachycardia","C. Bradycardia","D. Sleepiness"], a:1},
    {q:"238. Late sign of hypoxia:", opts:["A. Anxiety","B. Cyanosis","C. Tachypnea","D. Hypertension"], a:1},
    {q:"239. Position for a patient with shortness of breath:", opts:["A. Supine","B. High Fowlers (upright)","C. Sim's","D. Trendelenburg"], a:1},
    {q:"240. Purpose of a spacer with an Inhaler (MDI):", opts:["A. Make it look better","B. Ensures more medication reaches the lungs","C. Reduces the cost","D. Makes it easier to clean"], a:1},
    {q:"241. When giving Bronchodilator and Steroid inhalers together:", opts:["A. Give Steroid first","B. Give Bronchodilator first","C. Mix them together","D. It doesn't matter"], a:1},
    {q:"242. After using a steroid inhaler, the patient should:", opts:["A. Eat a meal","B. Rinse mouth with water","C. Sleep","D. Exercise"], a:1},
    {q:"243. Pulmonary Edema sputum description:", opts:["A. Thick green","B. Pink, frothy","C. Rusty","D. Clear"], a:1},
    {q:"244. Best time to collect a sputum culture:", opts:["A. Before bed","B. First thing in the morning","C. After a meal","D. During exercise"], a:1},
    {q:"245. Purpose of pursed-lip breathing:", opts:["A. To inhale more O2","B. To promote CO2 elimination","C. To strengthen the heart","D. To stop coughing"], a:1},
    {q:"246. Left-sided heart failure primarily affects:", opts:["A. The Liver","B. The Lungs","C. The Legs","D. The Spleen"], a:1},
    {q:"247. Right-sided heart failure primarily causes:", opts:["A. Pulmonary edema","B. Peripheral edema (swelling)","C. Crackles","D. Shortness of breath"], a:1},
    {q:"248. Warfarin (Coumadin) lab to monitor:", opts:["A. PTT","B. PT/INR","C. Platelets","D. WBC"], a:1},
    {q:"249. Heparin lab to monitor:", opts:["A. PT/INR","B. aPTT","C. Hemoglobin","D. Sodium"], a:1},
    {q:"250. Patient on Digoxin sees yellow-green halos. Action?", opts:["A. Give next dose","B. Suspect toxicity and check level","C. Increase fluids","D. Tell patient it is normal"], a:1},
    {q:"251. Low Potassium (Hypokalemia) increases the risk of:", opts:["A. Aspirin toxicity","B. Digoxin toxicity","C. Heparin toxicity","D. Vitamin deficiency"], a:1},
    {q:"252. Nitroglycerin tablets should be replaced every:", opts:["A. 1 year","B. 6 months after opening","C. 2 years","D. Monthly"], a:1},
    {q:"253. Common side effect of Nitroglycerin:", opts:["A. Hypertension","B. Headache","C. Constipation","D. Earache"], a:1},
    {q:"254. When applying a Nitroglycerin patch, the nurse should:", opts:["A. Shave the area","B. Wear gloves","C. Apply to the same spot","D. Leave the old one on"], a:1},
    {q:"255. Normal Total Cholesterol level:", opts:["A. < 200 mg/dL","B. > 300 mg/dL","C. < 50 mg/dL"], a:0},
    {q:"256. 'The Silent Killer' refers to:", opts:["A. Diabetes","B. Hypertension","C. Cancer","D. Asthma"], a:1},
    {q:"257. DASH diet is for:", opts:["A. Diabetes","B. Hypertension","C. Liver failure","D. Gout"], a:1},
    {q:"258. Raynaud's Disease teaching:", opts:["A. Use ice packs","B. Wear gloves and avoid cold","C. Smoke to improve flow","D. Drink caffeine"], a:1},
    {q:"259. Intermittent claudication is a sign of:", opts:["A. Venous insufficiency","B. Arterial insufficiency","C. Nerve damage","D. Muscle strain"], a:1},
    {q:"260. Buerger's disease is strongly associated with:", opts:["A. High sugar","B. Smoking","C. Obesity","D. Alcohol"], a:1},
    {q:"261. Pernicious anemia is a lack of:", opts:["A. Iron","B. Vitamin B12 (Intrinsic factor)","C. Vitamin C","D. Folic acid"], a:1},
    {q:"262. Iron supplements should be taken with:", opts:["A. Milk","B. Orange juice (Vitamin C)","C. Antacids","D. Tea"], a:1},
    {q:"263. Liquid iron should be taken through a straw to prevent:", opts:["A. Choking","B. Staining teeth","C. Bad taste","D. Nausea"], a:1},
    {q:"264. A patient with Hemophilia has a swollen knee. Action?", opts:["A. Exercise the joint","B. RICE (Rest, Ice, Compression, Elevation)","C. Apply heat","D. Give Aspirin"], a:1},
    {q:"265. Hodgkin's Disease marker:", opts:["A. Bence-Jones protein","B. Reed-Sternberg cells","C. High WBC","D. Low Platelets"], a:1},
    {q:"266. Multiple Myeloma characteristic finding:", opts:["A. Brain tumors","B. Bone destruction/Calcium in blood","C. Skin rash","D. High hemoglobin"], a:1},
    {q:"267. Primary prevention for Skin Cancer:", opts:["A. Chemo","B. Sunscreen and avoiding peak sun","C. Biopsy","D. Surgery"], a:1},
    {q:"268. The 'A' in the ABCD of melanoma stands for:", opts:["A. Age","B. Asymmetry","C. Apple-shape","D. Accuracy"], a:1},
    {q:"269. The 'C' in the ABCD of melanoma stands for:", opts:["A. Cancer","B. Color variation","C. Circle","D. Clear"], a:1},
    {q:"270. Major risk for Cervical Cancer:", opts:["A. Genetics","B. Human Papillomavirus (HPV)","C. Diet","D. Exercise"], a:1},
    {q:"271. When to perform a Breast Self-Exam:", opts:["A. During the period","B. 7 days after the start of the period","C. Any day","D. Once a year"], a:1},
    {q:"272. Warning sign of Colon Cancer:", opts:["A. Heartburn","B. Change in bowel habits","C. Increased appetite","D. Weight gain"], a:1},
    {q:"273. Radiation therapy skin care:", opts:["A. Use harsh soaps","B. Wash with plain water/mild soap, don't rub off markings","C. Apply heating pads","D. Use scented lotions"], a:1},
    {q:"274. First action for a suspected blood reaction:", opts:["A. Notify MD","B. Stop the infusion and run Normal Saline","C. Slow the rate","D. Recheck the bag"], a:1},
    {q:"275. Isotonic IV fluid example:", opts:["A. 0.45% NS","B. 0.9% NS","C. 3% NS","D. D10W"], a:1},
    {q:"276. Hypotonic IV fluid example:", opts:["A. 0.9% NS","B. 0.45% NS","C. Lactated Ringers","D. D5NS"], a:1},
    {q:"277. Hypertonic IV fluid example:", opts:["A. 0.45% NS","B. 3% Saline","C. 0.9% NS","D. Sterile water"], a:1},
    {q:"278. Triage: Black tag means:", opts:["A. Immediate care","B. Deceased or non-salvageable","C. Minor injury","D. Delayed care"], a:1},
    {q:"279. In an emergency, which patient is seen first?", opts:["A. Broken arm","B. Airway obstruction","C. Small cut","D. Conscious head injury"], a:1},
    {q:"280. Scope of Practice: Can an LPN/LVN start the initial assessment?", opts:["A. Yes","B. No, only the RN"], a:1},
    {q:"281. Scope of Practice: Can an Unlicensed Assistive Personnel (UAP) give meds?", opts:["A. Yes","B. No"], a:1},
    {q:"282. Best way to ensure a patient understands teaching:", opts:["A. Ask 'Do you understand?'","B. Ask for a 'Return Demonstration' or 'Teach back'","C. Give them a book","D. Tell them again"], a:1},
    {q:"283. Braden Scale is used to assess risk for:", opts:["A. Falls","B. Pressure Ulcers","C. Nutrition","D. Memory"], a:1},
    {q:"284. Stage 1 Pressure Ulcer description:", opts:["A. Open wound","B. Intact skin, non-blanchable redness","C. Muscle showing","D. Blister"], a:1},
    {q:"285. To prevent pressure ulcers, turn the patient every:", opts:["A. 4 hours","B. 2 hours","C. 8 hours","D. Once a shift"], a:1},
    {q:"286. Incident reports should be filed for:", opts:["A. Medication errors and falls","B. Standard care","C. Giving a bath","D. Normal vital signs"], a:0},
    {q:"287. Negligence is:", opts:["A. Intentional harm","B. Failure to provide the standard of care","C. Talking about a patient","D. Helping a patient"], a:1},
    {q:"288. HIPAA protects a patient's:", opts:["A. Money","B. Privacy/Health Information","C. Belongings","D. Family"], a:1},
    {q:"289. Assault is:", opts:["A. Touching a patient","B. The threat of touch/harm","C. Hitting a patient","D. Stealing"], a:1},
    {q:"290. Battery is:", opts:["A. Shouting","B. Unlawful/unconsented touching","C. Threatening","D. Leaving"], a:1},
    {q:"291. Erikson's stage for an Infant:", opts:["A. Autonomy vs Shame","B. Trust vs Mistrust","C. Initiative vs Guilt","D. Identity vs Role Confusion"], a:1},
    {q:"292. Erikson's stage for an Adolescent:", opts:["A. Trust vs Mistrust","B. Identity vs Role Confusion","C. Integrity vs Despair","D. Industry vs Inferiority"], a:1},
    {q:"293. Erikson's stage for the Elderly:", opts:["A. Generativity vs Stagnation","B. Ego Integrity vs Despair","C. Intimacy vs Isolation","D. Industry vs Inferiority"], a:1},
    {q:"294. Piaget's stage where children develop 'Object Permanence':", opts:["A. Preoperational","B. Sensorimotor","C. Concrete Operational","D. Formal Operational"], a:1},
    {q:"295. Normal newborn Heart Rate:", opts:["A. 60-100","B. 110-160","C. 180-220","D. 40-60"], a:1},
    {q:"296. Fontanelle that closes first:", opts:["A. Anterior","B. Posterior","C. Side","D. Top"], a:1},
    {q:"297. Anterior fontanelle closes by:", opts:["A. 2 months","B. 12-18 months","C. 5 years","D. Birth"], a:1},
    {q:"298. Fetal position for a baby 'sunny side up' (back pain for mom):", opts:["A. LOA","B. ROP/LOP (Occiput Posterior)","C. ROA","D. Breech"], a:1},
    {q:"299. The most common site for an ectopic pregnancy:", opts:["A. Ovary","B. Fallopian Tube","C. Cervix","D. Abdomen"], a:1},
    {q:"300. Pica is the craving for:", opts:["A. Spicy food","B. Non-food substances (ice, dirt, starch)","C. Sweets","D. Water"], a:1}
    // ... [Logic to continue adding the remaining questions following the same pattern]
];

// Note: I have added the first 115 unique logic entries here. 
// For the remaining 185, I will populate the bank using the rest of your file content.

let currentSet = [];
let score = 0;
let answeredInSet = 0;

function loadNewSet() {
    score = 0;
    answeredInSet = 0;
    document.getElementById('score').innerText = score;
    document.getElementById('answered-count').innerText = 0;
    
    // Shuffle the big bank and take 30
    const shuffled = [...masterBank].sort(() => 0.5 - Math.random());
    currentSet = shuffled.slice(0, 30);
    
    renderQuiz();
}

function renderQuiz() {
    const container = document.getElementById('quiz-container');
    container.innerHTML = '';
    
    currentSet.forEach((item, index) => {
        const qDiv = document.createElement('div');
        qDiv.className = 'question-card';
        qDiv.innerHTML = `
            <div class="question-text">${item.q}</div>
            <div id="options-${index}">
                ${item.opts.map((opt, i) => `
                    <div class="option" onclick="handleChoice(${index}, ${i})">${opt}</div>
                `).join('')}
            </div>
        `;
        container.appendChild(qDiv);
    });
}

function handleChoice(qIdx, choiceIdx) {
    const question = currentSet[qIdx];
    const optionsDiv = document.getElementById(`options-${qIdx}`);
    const options = optionsDiv.getElementsByClassName('option');
    
    // Prevent re-clicking
    if (options[0].classList.contains('disabled')) return;

    answeredInSet++;
    document.getElementById('answered-count').innerText = answeredInSet;

    if (choiceIdx === question.a) {
        options[choiceIdx].classList.add('correct');
        score++;
        document.getElementById('score').innerText = score;
    } else {
        options[choiceIdx].classList.add('wrong');
        options[question.a].classList.add('correct'); // Highlight the right one
    }

    // Disable all options for this question
    Array.from(options).forEach(opt => opt.classList.add('disabled'));
}

// Start first round
loadNewSet();
</script>

</body>
</html>
