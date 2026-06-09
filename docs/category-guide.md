# Category Guide - xlsform-vn-hub

## How categories work

Each **permutation** (by field) can contain **multiple categories** at the same time because each field might be used in different scenarios.

Example:
- `full_name` belongs to `personal_info`, `identification`, `kyc`, and `legal_document`.

### Rules

1. **In JSON**:
   - `"categories"` is **array** → list down **all** category that permutation belongs to.
   - `"tags"` for more reference & supporting index (pdpd, required_by_law, common…).

3. **Current Category** (Actively expanding):

| Category              | Vietnamese Description                         | Typical fields |
|-----------------------|-------------------------------------------|----------------|
| `personal_info`       | Thông tin cá nhân cơ bản                  | full_name, gender, date_of_birth, occupation |
| `address`             | Địa chỉ & hành chính                      | full_address, address_hierarchy, province, district |
| `identification`      | Giấy tờ tùy thân                          | cccd, passport, phone_number, email |
| `kyc`                 | Know Your Customer (xác minh danh tính)   | full_name, cccd, phone, address |
| `legal_document`      | Hồ sơ pháp lý, hợp đồng                   | full_name, cccd, address |
| `health`              | Y tế, bảo hiểm                            | gender, date_of_birth, ethnicity, blood_type |
| `education`           | Giáo dục, tuyển sinh                      | full_name, date_of_birth, school_level |
| `finance`             | Tài chính, ngân hàng                      | full_name, phone, cccd, occupation |
| `agriculture`         | Nông nghiệp, khảo sát nông thôn          | address_hierarchy, land_plot |
| `survey_common`       | Câu hỏi khảo sát chung                    | yes_no, ethnicity, languages |

### Real examples

```json
{
  "permutation_id": "full_name",
  "categories": ["personal_info", "identification", "kyc", "legal_document"],
  "tags": ["pdpd", "required_by_law", "common"]
}