# 🧬 Medical Data Analysis for Duchenne Muscular Dystrophy (DMD)

## Overview
This project provides a **data-driven analysis** of clinical variables in Duchenne Muscular Dystrophy (DMD) patients, including age, mobility, gene mutation types, therapy, and cardiac function. The goal is to model disease progression and assist researchers and clinicians in understanding key patterns.

## Installation
```bash
# Clone the repository
git clone <repo_url>

# Install dependencies
pip install -r requirements.txt
```

## Usage
- Import the provided Python functions.
- Use `create_Age_at_diagnosis(row)` to generate logical diagnosis ages.
- Analyze clinical variables and simulate disease progression.

## Function: `create_Age_at_diagnosis(row)`
### Purpose
Generate a **logical age of diagnosis** corresponding to the current age of the patient.

### Medical Logic
- Diagnosis usually occurs between **3 and 10 years old**.
- Cannot exceed the **current age**.
- Minimum possible age: **3 years**.
- Maximum possible age: **10 years**.

```python
def create_Age_at_diagnosis(row):
    current_age = row['Age']
    max_age_rand = min(10, current_age)
    if max_age_rand >= 3:
        return np.random.randint(3, max_age_rand + 1)
    else:
        return 3
```

## Gender Distribution
- **Males**: Higher percentage because they develop the disease.
- **Females**: Typically carriers, usually asymptomatic.

## Mobility Status by Age
| Age Group | Stage | Mobility Ability | Approximate Percentage |
|-----------|-------|----------------|-----------------------|
| Under 10 | Early Stage | Able to walk | ✅ Most can walk |
| 10-12 | Transitional Stage I | ~75% can walk | ⚖ |
| 12-15 | Transitional Stage II | ~80% unable to walk | ❌ |
| Over 15 | Advanced Stage | Unable to walk | 🚫 Nearly all |

## Gene Mutation Types
| Mutation Type | Incidence Rate | Severity Level |
|---------------|----------------|----------------|
| Deletion | 65-70% | Moderate to Severe |
| Point Mutation | 20-25% | Variable |
| Duplication | 10-15% | Mild to Moderate |

### Mutation Examples
**Deletion:** Exon 45, Exon 45–50, Exon 48–52, Exon 3–7

**Duplication:** Exon 2, Exon 44, Exon 8–9

**Point Mutation:** Exon 23, Exon 51, Exon 14

## Family History
- 30–40% inherited (positive family history).
- 60–70% due to **de novo** mutations.

## Creatine Kinase (CK) Levels
- Peak 10–20× upper limit at age 2.
- Decrease ~25% per year as muscle tissue replaced by fat/fibrotic tissue.
- Female carriers: normal levels.
- Advanced disease: may normalize due to muscle loss.

## Steroid Therapy
**Treatment Statistics:**
- 84% of males receive steroids by age 8.
- Usage declines after age 10.

**Reasons not to start:**
- Parental concerns.
- Lack of prescription.

**Optimal Start:**
- Age 4–6 years.
- Motor skills plateau or start to decline, but independent walking possible.

## Left Ventricular Ejection Fraction (LVEF%)
**Without Steroids:**
- Rapid deterioration, early heart failure (10–14y).
- By 18, most show reduced LVEF (<55%).

**With Steroids:**
- Slower LVEF decline.
- Preserves cardiac muscle, delays cardiomyopathy.
- LVEF remains >50–55% longer.

## Overall Summary
- DMD is genetically complex and progressive.
- Early diagnosis + steroid therapy improves outcomes.
- Data analysis enables accurate modeling of disease progression.

## License
MIT License

---

For Arabic version, see [README_AR.md].
