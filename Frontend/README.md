# 🏗️ **ADAPTIVE FORM VALIDATION PROTOCOL SYSTEM**
## For 2D to 3D Tile Visualization Platform

---

## 📋 **TABLE OF CONTENTS**

1. **[PROTOCOL 1](#protocol-1)** - Core Validation Engine (Refined)
2. **[PROTOCOL 2](#protocol-2)** - Authentication Forms
3. **[PROTOCOL 3](#protocol-3)** - Project Management Forms
4. **[PROTOCOL 4](#protocol-4)** - Floor Plan Upload & Calibration
5. **[PROTOCOL 5](#protocol-5)** - Tile Selection & Placement
6. **[PROTOCOL 6](#protocol-6)** - Quote & Material List Generation
7. **[PROTOCOL 7](#protocol-7)** - Collaboration & Sharing Forms
8. **[PROTOCOL 8](#protocol-8)** - Multi-Step Wizard Validation
9. **[PROTOCOL 9](#protocol-9)** - Real-Time Collaborative Validation
10. **[PROTOCOL 10](#protocol-10)** - Advanced 3D Parameter Validation

---

# **PROTOCOL 1: Core Validation Engine (Refined)**

## **Purpose**
Universal validation framework for all form types. Implements Strategy Pattern with improved extensibility and performance.

## **Architecture Diagram**

```
┌─────────────────────────────────────────────────────┐
│         USER INTERACTION (Input Event)              │
└────────────────┬────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────┐
│      handleChange() → setState(null)                │
│      (Reset to pristine state)                      │
└────────────────┬────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────┐
│    ON SUBMIT: validateAllFields()                   │
│    (Iterate through validationRanges)               │
└────────────────┬────────────────────────────────────┘
                 │
         ┌───────┴────────┐
         ▼                ▼
    ┌────────┐      ┌──────────────┐
    │INVALID │      │ FIELD MAPPING│
    │ (Set   │      │ RESOLUTION   │
    │false)  │      │ (UI→Data)    │
    └────────┘      └──────────────┘
         │                │
         └───────┬────────┘
                 ▼
         ┌──────────────────┐
         │STRATEGY DISPATCH │
         │ByType           │
         └────────┬─────────┘
                 ▼
         ┌──────────────────┐
         │VALIDATION        │
         │ENGINE            │
         └────────┬─────────┘
                 ▼
         ┌──────────────────┐
         │DI: setState()    │
         │via setters       │
         └────────┬─────────┘
                 ▼
         ┌──────────────────┐
         │VISUAL FEEDBACK   │
         │CSS Decorator     │
         └────────┬─────────┘
                 ▼
         ┌──────────────────┐
         │ SUBMIT/ERROR     │
         │ DECISION         │
         └──────────────────┘
```

## **Core Components**

### **1. Validation Rule Configuration Factory**

```typescript
// ============================================================================
// VALIDATION RULE SCHEMA - EXTENSIBLE CONFIGURATION MATRIX
// ============================================================================
interface ValidationRule {
  field: string;                    // Primary key for UI-to-data mapping
  required: boolean;                // Mandatory field flag
  type: ValidationType;             // Type-specific strategy selector
  min?: number;                     // Inclusive lower boundary
  max?: number;                     // Inclusive upper boundary
  unit?: string;                    // Display unit (non-functional)
  pattern?: string;                 // Documentation pattern
  allowedValues?: string[];         // Whitelist enum values
  sanitizer?: (value: any) => any; // ENHANCED: Custom sanitization
  validator?: (value: any) => boolean; // ENHANCED: Custom validation logic
  errorMessage?: string;            // ENHANCED: Custom error message
  dependencies?: string[];          // ENHANCED: Cross-field dependencies
}

// ============================================================================
// VALIDATION TYPE ENUM - STRATEGY SELECTOR
// ============================================================================
enum ValidationType {
  TEXT = 'text',                    // String validation + sanitization
  NUMBER = 'number',               // Float validation + boundary checks
  INTEGER = 'integer',             // Integer-only constraint validation
  SELECT = 'select',               // Enum validation (whitelist)
  DATE = 'date',                   // ISO-8601 date format validation
  EMAIL = 'email',                 // Email format validation
  PHONE = 'phone',                 // Phone number validation
  TIME_RANGE = 'timeRange',        // Bi-directional time range
  NUMBER_RANGE = 'numberRange',    // Numeric range validation
  FILE = 'file',                   // ENHANCED: File upload validation
  CUSTOM = 'custom'                // ENHANCED: Custom validator callback
}

// ============================================================================
// VALIDATION RULE EXAMPLES BY DOMAIN
// ============================================================================

// EXAMPLE: Text Field (Project Name)
const projectNameRule: ValidationRule = {
  field: 'Project Name',
  required: true,
  type: ValidationType.TEXT,
  min: 3,
  max: 100,
  pattern: 'Alphanumeric with spaces and hyphens',
  sanitizer: (value) => value.trim().replace(/[^a-zA-Z0-9\s\-]/g, ''),
  errorMessage: 'Project name must be 3-100 characters',
  dependencies: [] // No cross-field dependencies
};

// EXAMPLE: Number Field with Custom Validator (Room Width)
const roomWidthRule: ValidationRule = {
  field: 'Room Width',
  required: true,
  type: ValidationType.NUMBER,
  min: 0.5,
  max: 50,
  unit: 'meters',
  validator: (value) => value > 0 && value <= 50,
  errorMessage: 'Width must be between 0.5m and 50m',
  sanitizer: (value) => {
    if (isNaN(value) || !isFinite(value)) return '';
    return parseFloat(value.toFixed(2));
  }
};

// EXAMPLE: File Upload (Floor Plan Image)
const floorPlanFileRule: ValidationRule = {
  field: 'Floor Plan Image',
  required: true,
  type: ValidationType.FILE,
  validator: (file) => {
    if (!file) return false;
    const validTypes = ['image/jpeg', 'image/png', 'application/pdf'];
    const maxSize = 10 * 1024 * 1024; // 10MB
    return validTypes.includes(file.type) && file.size <= maxSize;
  },
  errorMessage: 'File must be JPG, PNG, or PDF (max 10MB)'
};

// EXAMPLE: Select Field with Enum (Tile Material)
const tileMaterialRule: ValidationRule = {
  field: 'Tile Material',
  required: true,
  type: ValidationType.SELECT,
  allowedValues: ['ceramic', 'porcelain', 'stone', 'marble', 'glass'],
  errorMessage: 'Please select a valid tile material'
};

// EXAMPLE: Range Field with Dependencies (Price Range)
const priceRangeRule: ValidationRule = {
  field: 'Price Range',
  required: true,
  type: ValidationType.NUMBER_RANGE,
  min: 0,
  max: 10000,
  unit: 'USD',
  dependencies: ['minPrice', 'maxPrice'], // Cross-field validation
  validator: (values) => {
    const [min, max] = values;
    return min < max && min >= 0 && max <= 10000;
  },
  errorMessage: 'Min price must be less than max price'
};
```

### **2. Field Mapping Resolution Engine (Enhanced)**

```typescript
// ============================================================================
// FIELD MAPPING - UI LABEL TO FORMDATA PROPERTY BINDING
// ============================================================================
// Maps UI presentation layer to data persistence layer
// Enables internationalization and refactoring without breaking contracts

type FieldMapping = Record<string, string | string[]>;

interface FieldMappingConfig {
  mapping: FieldMapping;
  reverseMapping?: Record<string, string>; // ENHANCED: Data to UI reverse mapping
  grouping?: Record<string, string[]>;     // ENHANCED: Group related fields
  hierarchy?: Record<string, string>;      // ENHANCED: Parent-child relationships
}

// ============================================================================
// MAPPING RESOLUTION ALGORITHM
// ============================================================================

function resolveFieldMapping(uiLabel: string, mapping: FieldMapping): string | string[] {
  // Direct lookup in field mapping
  const mapped = mapping[uiLabel];
  
  if (!mapped) {
    throw new Error(`Field mapping not found for: ${uiLabel}`);
  }
  
  // Return string for single field, array for range fields
  return mapped;
}

function isRangeField(mappedField: string | string[]): boolean {
  return Array.isArray(mappedField) && mappedField.length === 2;
}

// ============================================================================
// EXAMPLE FIELD MAPPINGS BY DOMAIN
// ============================================================================

// Authentication Domain
const authFieldMapping: FieldMappingConfig = {
  mapping: {
    'Email Address': 'email',
    'Password': 'password',
    'Confirm Password': 'confirmPassword',
    'Full Name': 'fullName',
    'Phone Number': 'phoneNumber',
    'Company Name': 'companyName'
  },
  grouping: {
    personal: ['fullName', 'email', 'phoneNumber'],
    credentials: ['password', 'confirmPassword'],
    business: ['companyName']
  }
};

// Project Management Domain
const projectFieldMapping: FieldMappingConfig = {
  mapping: {
    'Project Name': 'name',
    'Project Description': 'description',
    'Client Name': 'clientName',
    'Budget Range': ['minBudget', 'maxBudget'],
    'Deadline': 'deadline',
    'Project Status': 'status',
    'Team Members': 'teamMembers'
  },
  hierarchy: {
    'Project Name': 'root',
    'Project Description': 'Project Name',
    'Client Name': 'Project Name'
  }
};

// Floor Plan Domain
const floorPlanFieldMapping: FieldMappingConfig = {
  mapping: {
    'Floor Plan Image': 'imageFile',
    'Room Width': 'width',
    'Room Depth': 'depth',
    'Room Height': 'height',
    'Calibration Reference': 'calibrationDistance',
    'Wall Thickness': 'wallThickness',
    'Lighting Type': 'lightingType',
    'Surface Texture': 'texture'
  },
  grouping: {
    dimensions: ['width', 'depth', 'height'],
    calibration: ['imageFile', 'calibrationDistance'],
    environment: ['lightingType', 'texture']
  }
};

// Tile Selection Domain
const tileFieldMapping: FieldMappingConfig = {
  mapping: {
    'Tile Material': 'material',
    'Tile Size': ['tileWidth', 'tileHeight'],
    'Color': 'color',
    'Finish': 'finish',
    'Price Per Unit': 'pricePerUnit',
    'Quantity': 'quantity',
    'Total Cost': 'totalCost'
  },
  grouping: {
    properties: ['material', 'color', 'finish'],
    dimensions: ['tileWidth', 'tileHeight'],
    pricing: ['pricePerUnit', 'quantity', 'totalCost']
  }
};
```

### **3. State Management (Optimized)**

```typescript
// ============================================================================
// VALIDATION STATE MANAGEMENT - REACT HOOKS PATTERN (ENHANCED)
// ============================================================================

// State value enumeration
type ValidationState = null | false | true; // null: pristine, false: invalid, true: valid

// State lifecycle
interface ValidationStateConfig {
  initial: ValidationState;     // Initial state on mount
  onInput: ValidationState;     // State on user input
  onValidation: ValidationState; // State after validation (false|null)
  onSuccess: ValidationState;   // State on successful submission
}

// ============================================================================
// HOOKS SETUP PATTERN - MUST FOLLOW THIS ORDER
// ============================================================================

// Step 1: Define state constants
const VALIDATION_INITIAL = null;
const VALIDATION_INVALID = false;
const VALIDATION_VALID = true;

// Step 2: Create individual field validation states
const [emailValid, setEmailValid] = useState<ValidationState>(VALIDATION_INITIAL);
const [passwordValid, setPasswordValid] = useState<ValidationState>(VALIDATION_INITIAL);
const [projectNameValid, setProjectNameValid] = useState<ValidationState>(VALIDATION_INITIAL);

// Step 3: Create error message states (ENHANCED)
const [emailError, setEmailError] = useState<string>('');
const [passwordError, setPasswordError] = useState<string>('');
const [projectNameError, setProjectNameError] = useState<string>('');

// Step 4: Create ref map for auto-focus
const inputRefs = useRef<Record<string, HTMLInputElement | null>>({
  email: null,
  password: null,
  projectName: null
});

// ============================================================================
// DEPENDENCY INJECTION - VALIDATION SETTERS MAP (ENHANCED)
// ============================================================================
// Must be created AFTER all useState declarations

interface ValidationSettersMap {
  [fieldName: string]: {
    setValid: (state: ValidationState) => void;
    setError: (message: string) => void;
  };
}

// Critical ordering: Created after ALL useState hooks
const validationSetters: ValidationSettersMap = {
  email: {
    setValid: setEmailValid,
    setError: setEmailError
  },
  password: {
    setValid: setPasswordValid,
    setError: setPasswordError
  },
  projectName: {
    setValid: setProjectNameValid,
    setError: setProjectNameError
  }
};

// ============================================================================
// VALIDATION STATE HELPER FUNCTIONS (ENHANCED)
// ============================================================================

// Get all validation states as object
function getValidationStates(): Record<string, ValidationState> {
  return {
    email: emailValid,
    password: passwordValid,
    projectName: projectNameValid
  };
}

// Check if any field has validation errors
function hasValidationErrors(): boolean {
  const states = getValidationStates();
  return Object.values(states).some(state => state === false);
}

// Reset all validation states to pristine
function resetValidationStates(): void {
  Object.values(validationSetters).forEach(setter => {
    setter.setValid(VALIDATION_INITIAL);
    setter.setError('');
  });
}

// Get all error messages
function getErrorMessages(): Record<string, string> {
  return {
    email: emailError,
    password: passwordError,
    projectName: projectNameError
  };
}
```

### **4. CSS Decorator (Enhanced)**

```typescript
// ============================================================================
// CSS DECORATOR - DYNAMIC CLASS APPLICATION (ENHANCED)
// ============================================================================
// Applies validation-based CSS classes for visual feedback

interface InputClassConfig {
  baseClass: string;
  validClass: string;
  invalidClass: string;
  disabledClass?: string;
  focusClass?: string;
}

const DEFAULT_INPUT_CLASS_CONFIG: InputClassConfig = {
  baseClass: 'px-4 py-2 border rounded-lg transition-all duration-200',
  validClass: 'border-green-500 bg-green-50',
  invalidClass: 'border-red-500 bg-red-50 focus:ring-red-500',
  disabledClass: 'opacity-50 cursor-not-allowed bg-gray-100',
  focusClass: 'ring-2 ring-offset-2'
};

function getInputClassName(
  validationState: ValidationState,
  config: InputClassConfig = DEFAULT_INPUT_CLASS_CONFIG,
  isDisabled: boolean = false
): string {
  let className = config.baseClass;

  if (isDisabled) {
    return `${className} ${config.disabledClass}`;
  }

  // Apply validation state styling
  switch (validationState) {
    case false: // Invalid
      className += ` ${config.invalidClass}`;
      break;
    case true: // Valid (rarely used)
      className += ` ${config.validClass}`;
      break;
    case null: // Pristine (neutral)
      className += ' border-gray-300';
      break;
  }

  return className;
}

// ============================================================================
// ENHANCED: CUSTOM CSS CLASS BUILDER
// ============================================================================

function buildInputClass(
  validationState: ValidationState,
  additionalClasses?: string
): string {
  let baseClass = 'px-4 py-2 border rounded-lg transition-colors';
  let stateClass = '';

  if (validationState === false) {
    stateClass = 'border-red-500 bg-red-50 focus:ring-red-500';
  } else if (validationState === true) {
    stateClass = 'border-green-500 bg-green-50 focus:ring-green-500';
  } else {
    stateClass = 'border-gray-300 focus:ring-blue-500';
  }

  return `${baseClass} ${stateClass} ${additionalClasses || ''}`;
}
```

### **5. Field Validation Strategy Engine (Refined)**

```typescript
// ============================================================================
// VALIDATION STRATEGY ENGINE - CORE VALIDATION LOGIC
// ============================================================================

interface ValidationResult {
  isValid: boolean;
  message: string;
  fieldName: string;
  timestamp: number;
}

class ValidationStrategyEngine {
  // ========================================================================
  // STRATEGY 1: TEXT VALIDATION
  // ========================================================================
  static validateText(
    value: string,
    rule: ValidationRule
  ): ValidationResult {
    const trimmedValue = value?.trim() || '';

    // Check required constraint
    if (rule.required && !trimmedValue) {
      return {
        isValid: false,
        message: `${rule.field} is required`,
        fieldName: rule.field,
        timestamp: Date.now()
      };
    }

    // If not required and empty, return valid
    if (!rule.required && !trimmedValue) {
      return {
        isValid: true,
        message: '',
        fieldName: rule.field,
        timestamp: Date.now()
      };
    }

    // Check length constraints
    if (rule.min && trimmedValue.length < rule.min) {
      return {
        isValid: false,
        message: `${rule.field} must be at least ${rule.min} characters`,
        fieldName: rule.field,
        timestamp: Date.now()
      };
    }

    if (rule.max && trimmedValue.length > rule.max) {
      return {
        isValid: false,
        message: `${rule.field} must be at most ${rule.max} characters`,
        fieldName: rule.field,
        timestamp: Date.now()
      };
    }

    // Apply custom validator if provided
    if (rule.validator && !rule.validator(trimmedValue)) {
      return {
        isValid: false,
        message: rule.errorMessage || `${rule.field} is invalid`,
        fieldName: rule.field,
        timestamp: Date.now()
      };
    }

    return {
      isValid: true,
      message: '',
      fieldName: rule.field,
      timestamp: Date.now()
    };
  }

  // ========================================================================
  // STRATEGY 2: NUMBER VALIDATION
  // ========================================================================
  static validateNumber(
    value: any,
    rule: ValidationRule
  ): ValidationResult {
    const numValue = parseFloat(value);

    // Check required constraint
    if (rule.required && (value === '' || value === null || value === undefined)) {
      return {
        isValid: false,
        message: `${rule.field} is required`,
        fieldName: rule.field,
        timestamp: Date.now()
      };
    }

    // Check for valid number
    if (isNaN(numValue) || !isFinite(numValue)) {
      return {
        isValid: false,
        message: `${rule.field} must be a valid number`,
        fieldName: rule.field,
        timestamp: Date.now()
      };
    }

    // Check min boundary
    if (rule.min !== undefined && numValue < rule.min) {
      return {
        isValid: false,
        message: `${rule.field} must be at least ${rule.min} ${rule.unit || ''}`,
        fieldName: rule.field,
        timestamp: Date.now()
      };
    }

    // Check max boundary
    if (rule.max !== undefined && numValue > rule.max) {
      return {
        isValid: false,
        message: `${rule.field} must be at most ${rule.max} ${rule.unit || ''}`,
        fieldName: rule.field,
        timestamp: Date.now()
      };
    }

    // Apply custom validator
    if (rule.validator && !rule.validator(numValue)) {
      return {
        isValid: false,
        message: rule.errorMessage || `${rule.field} is invalid`,
        fieldName: rule.field,
        timestamp: Date.now()
      };
    }

    return {
      isValid: true,
      message: '',
      fieldName: rule.field,
      timestamp: Date.now()
    };
  }

  // ========================================================================
  // STRATEGY 3: EMAIL VALIDATION
  // ========================================================================
  static validateEmail(
    value: string,
    rule: ValidationRule
  ): ValidationResult {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    const trimmedValue = value?.trim() || '';

    if (rule.required && !trimmedValue) {
      return {
        isValid: false,
        message: 'Email is required',
        fieldName: rule.field,
        timestamp: Date.now()
      };
    }

    if (trimmedValue && !emailRegex.test(trimmedValue)) {
      return {
        isValid: false,
        message: 'Please enter a valid email address',
        fieldName: rule.field,
        timestamp: Date.now()
      };
    }

    return {
      isValid: true,
      message: '',
      fieldName: rule.field,
      timestamp: Date.now()
    };
  }

  // ========================================================================
  // STRATEGY 4: RANGE VALIDATION (Min/Max)
  // ========================================================================
  static validateRange(
    values: [number, number],
    rule: ValidationRule
  ): ValidationResult {
    const [minVal, maxVal] = values;

    if (!minVal || !maxVal) {
      return {
        isValid: false,
        message: `Both ${rule.field} values are required`,
        fieldName: rule.field,
        timestamp: Date.now()
      };
    }

    if (minVal >= maxVal) {
      return {
        isValid: false,
        message: `Minimum value must be less than maximum value`,
        fieldName: rule.field,
        timestamp: Date.now()
      };
    }

    if (rule.validator && !rule.validator(values)) {
      return {
        isValid: false,
        message: rule.errorMessage || 'Range validation failed',
        fieldName: rule.field,
        timestamp: Date.now()
      };
    }

    return {
      isValid: true,
      message: '',
      fieldName: rule.field,
      timestamp: Date.now()
    };
  }

  // ========================================================================
  // STRATEGY 5: SELECT/ENUM VALIDATION
  // ========================================================================
  static validateSelect(
    value: string,
    rule: ValidationRule
  ): ValidationResult {
    if (rule.required && !value) {
      return {
        isValid: false,
        message: `Please select a ${rule.field.toLowerCase()}`,
        fieldName: rule.field,
        timestamp: Date.now()
      };
    }

    if (value && rule.allowedValues && !rule.allowedValues.includes(value)) {
      return {
        isValid: false,
        message: `Invalid ${rule.field} selected`,
        fieldName: rule.field,
        timestamp: Date.now()
      };
    }

    return {
      isValid: true,
      message: '',
      fieldName: rule.field,
      timestamp: Date.now()
    };
  }

  // ========================================================================
  // STRATEGY 6: FILE VALIDATION
  // ========================================================================
  static validateFile(
    file: File | null,
    rule: ValidationRule
  ): ValidationResult {
    if (rule.required && !file) {
      return {
        isValid: false,
        message: `${rule.field} is required`,
        fieldName: rule.field,
        timestamp: Date.now()
      };
    }

    if (file && rule.validator && !rule.validator(file)) {
      return {
        isValid: false,
        message: rule.errorMessage || `Invalid ${rule.field}`,
        fieldName: rule.field,
        timestamp: Date.now()
      };
    }

    return {
      isValid: true,
      message: '',
      fieldName: rule.field,
      timestamp: Date.now()
    };
  }

  // ========================================================================
  // MAIN DISPATCHER - STRATEGY SELECTION
  // ========================================================================
  static validate(
    value: any,
    rule: ValidationRule
  ): ValidationResult {
    switch (rule.type) {
      case ValidationType.TEXT:
        return this.validateText(value, rule);
      case ValidationType.NUMBER:
        return this.validateNumber(value, rule);
      case ValidationType.INTEGER:
        return this.validateNumber(Math.floor(value), rule);
      case ValidationType.EMAIL:
        return this.validateEmail(value, rule);
      case ValidationType.SELECT:
        return this.validateSelect(value, rule);
      case ValidationType.FILE:
        return this.validateFile(value, rule);
      case ValidationType.NUMBER_RANGE:
      case ValidationType.TIME_RANGE:
        return this.validateRange(value, rule);
      case ValidationType.CUSTOM:
        if (rule.validator) {
          const isValid = rule.validator(value);
          return {
            isValid,
            message: isValid ? '' : (rule.errorMessage || 'Validation failed'),
            fieldName: rule.field,
            timestamp: Date.now()
          };
        }
        return {
          isValid: false,
          message: 'No custom validator provided',
          fieldName: rule.field,
          timestamp: Date.now()
        };
      default:
        return {
          isValid: true,
          message: '',
          fieldName: rule.field,
          timestamp: Date.now()
        };
    }
  }
}
```

### **6. Submit Handler with Auto-Focus Pattern**

```typescript
// ============================================================================
// FORM SUBMISSION VALIDATION PIPELINE - ORCHESTRATION LAYER
// ============================================================================

async function handleSubmit(
  event: React.FormEvent<HTMLFormElement>,
  validationRules: ValidationRule[],
  fieldMapping: FieldMappingConfig,
  validationSetters: ValidationSettersMap,
  inputRefs: React.MutableRefObject<Record<string, HTMLInputElement | null>>
): Promise<void> {
  event.preventDefault();

  // Step 1: Initialize tracking variables
  let hasErrors = false;
  let firstErrorField: string | null = null;
  const validationResults: ValidationResult[] = [];

  // Step 2: Get current form data (from state or refs)
  const formData = getFormData(); // Implement based on your component

  // Step 3: Validate all fields
  for (const rule of validationRules) {
    // Resolve field mapping
    const mappedField = fieldMapping.mapping[rule.field];
    if (!mappedField) {
      console.warn(`No mapping found for field: ${rule.field}`);
      continue;
    }

    // Get form data value
    let value: any;
    if (Array.isArray(mappedField)) {
      value = [formData[mappedField[0]], formData[mappedField[1]]];
    } else {
      value = formData[mappedField];
    }

    // Run validation strategy
    const result = ValidationStrategyEngine.validate(value, rule);
    validationResults.push(result);

    // Update validation state via DI
    const fieldName = Array.isArray(mappedField) ? mappedField[0] : mappedField;
    if (validationSetters[fieldName]) {
      validationSetters[fieldName].setValid(result.isValid ? null : false);
      validationSetters[fieldName].setError(result.message);
    }

    // Track first error for auto-focus
    if (!result.isValid) {
      hasErrors = true;
      if (!firstErrorField) {
        firstErrorField = fieldName;
      }
    }
  }

  // Step 4: Handle validation errors
  if (hasErrors) {
    // Auto-focus on first error field
    if (firstErrorField && inputRefs.current[firstErrorField]) {
      inputRefs.current[firstErrorField]?.focus();
      inputRefs.current[firstErrorField]?.scrollIntoView({ behavior: 'smooth' });
    }
    return; // Stop submission
  }

  // Step 5: All validations passed, proceed with submission
  try {
    const response = await submitFormToAPI(formData);
    
    // Reset validation states on success
    resetValidationStates();
    
    // Show success message
    showSuccessNotification('Form submitted successfully!');
    
    // Redirect or update UI
    handleSubmitSuccess(response);
  } catch (error) {
    console.error('Submission error:', error);
    showErrorNotification('Failed to submit form. Please try again.');
  }
}

// ============================================================================
// ACCESSIBILITY FOCUS PATTERN - FIRST ERROR AUTO-FOCUS
// ============================================================================
/*
 * IMPLEMENTATION PATTERN:
 * 
 * This pattern ensures keyboard-accessible error feedback by automatically
 * focusing the first invalid field when form submission fails.
 * 
 * KEY PRINCIPLES:
 * 1. Use plain variable (not state) to track first error synchronously
 * 2. Don't depend on async state updates for focus
 * 3. Focus happens immediately in same execution cycle
 * 4. Combine with smooth scroll for visibility
 * 
 * EXECUTION FLOW:
 * if (!firstErrorField) firstErrorField = fieldName; // Capture first error
 * ...after validation...
 * if (firstErrorField) {
 *   inputRefs.current[firstErrorField]?.focus();
 *   inputRefs.current[firstErrorField]?.scrollIntoView({ behavior: 'smooth' });
 * }
 * 
 * WHY IT WORKS:
 * - Synchronous variable assignment (not async state)
 * - No wait for React re-render
 * - DOM ref is already available
 * - Focus is set immediately on same JS call stack
 */
```

---

# **PROTOCOL 2: Authentication Forms**

## **Purpose**
Specialized validation for user registration, login, and password management.

## **Architecture**

```typescript
// ============================================================================
// AUTHENTICATION VALIDATION RULES
// ============================================================================

const authValidationRules: ValidationRule[] = [
  {
    field: 'Email Address',
    required: true,
    type: ValidationType.EMAIL,
    sanitizer: (value) => value.toLowerCase().trim(),
    errorMessage: 'Please enter a valid email address'
  },
  {
    field: 'Password',
    required: true,
    type: ValidationType.TEXT,
    min: 8,
    max: 50,
    validator: (value) => {
      // At least one uppercase, one lowercase, one number, one special char
      return /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]/.test(value);
    },
    errorMessage: 'Password must contain uppercase, lowercase, number, and special character',
    dependencies: []
  },
  {
    field: 'Confirm Password',
    required: true,
    type: ValidationType.TEXT,
    dependencies: ['password'],
    validator: (value, formData) => value === formData.password,
    errorMessage: 'Passwords do not match'
  },
  {
    field: 'Full Name',
    required: true,
    type: ValidationType.TEXT,
    min: 2,
    max: 50,
    sanitizer: (value) => value.trim(),
    errorMessage: 'Full name must be 2-50 characters'
  },
  {
    field: 'Phone Number',
    required: false,
    type: ValidationType.PHONE,
    validator: (value) => !value || /^\+?[1-9]\d{1,14}$/.test(value.replace(/\D/g, '')),
    errorMessage: 'Invalid phone number format'
  },
  {
    field: 'Company Name',
    required: true,
    type: ValidationType.TEXT,
    min: 2,
    max: 100,
    sanitizer: (value) => value.trim(),
    errorMessage: 'Company name must be 2-100 characters'
  }
];

// ============================================================================
// AUTHENTICATION FIELD MAPPING
// ============================================================================

const authFieldMapping: FieldMappingConfig = {
  mapping: {
    'Email Address': 'email',
    'Password': 'password',
    'Confirm Password': 'confirmPassword',
    'Full Name': 'fullName',
    'Phone Number': 'phoneNumber',
    'Company Name': 'companyName'
  },
  grouping: {
    credentials: ['email', 'password', 'confirmPassword'],
    personal: ['fullName', 'phoneNumber'],
    business: ['companyName']
  }
};

// ============================================================================
// AUTHENTICATION FORM COMPONENT PATTERN
// ============================================================================

function AuthenticationForm() {
  // State management
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [confirmPassword, setConfirmPassword] = useState('');
  const [fullName, setFullName] = useState('');
  const [phoneNumber, setPhoneNumber] = useState('');
  const [companyName, setCompanyName] = useState('');

  // Validation states
  const [emailValid, setEmailValid] = useState<ValidationState>(null);
  const [passwordValid, setPasswordValid] = useState<ValidationState>(null);
  const [confirmPasswordValid, setConfirmPasswordValid] = useState<ValidationState>(null);
  const [fullNameValid, setFullNameValid] = useState<ValidationState>(null);
  const [phoneNumberValid, setPhoneNumberValid] = useState<ValidationState>(null);
  const [companyNameValid, setCompanyNameValid] = useState<ValidationState>(null);

  // Error message states
  const [emailError, setEmailError] = useState('');
  const [passwordError, setPasswordError] = useState('');
  const [confirmPasswordError, setConfirmPasswordError] = useState('');
  const [fullNameError, setFullNameError] = useState('');
  const [phoneNumberError, setPhoneNumberError] = useState('');
  const [companyNameError, setCompanyNameError] = useState('');

  // Input refs for auto-focus
  const inputRefs = useRef<Record<string, HTMLInputElement | null>>({
    email: null,
    password: null,
    confirmPassword: null,
    fullName: null,
    phoneNumber: null,
    companyName: null
  });

  // Dependency injection
  const validationSetters: ValidationSettersMap = {
    email: { setValid: setEmailValid, setError: setEmailError },
    password: { setValid: setPasswordValid, setError: setPasswordError },
    confirmPassword: { setValid: setConfirmPasswordValid, setError: setConfirmPasswordError },
    fullName: { setValid: setFullNameValid, setError: setFullNameError },
    phoneNumber: { setValid: setPhoneNumberValid, setError: setPhoneNumberError },
    companyName: { setValid: setCompanyNameValid, setError: setCompanyNameError }
  };

  // Handle input change - reset validation to pristine
  const handleChange = (fieldName: string) => (e: React.ChangeEvent<HTMLInputElement>) => {
    const value = e.target.value;
    
    switch (fieldName) {
      case 'email':
        setEmail(value);
        setEmailValid(null);
        break;
      case 'password':
        setPassword(value);
        setPasswordValid(null);
        break;
      // ... other fields
    }
  };

  // Handle form submission
  const handleSubmit = async (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault();

    const formData = {
      email, password, confirmPassword, fullName, phoneNumber, companyName
    };

    let hasErrors = false;
    let firstErrorField: string | null = null;

    // Validate each rule
    for (const rule of authValidationRules) {
      const mappedField = authFieldMapping.mapping[rule.field];
      const value = formData[mappedField];

      const result = ValidationStrategyEngine.validate(value, rule);

      if (validationSetters[mappedField]) {
        validationSetters[mappedField].setValid(result.isValid ? null : false);
        validationSetters[mappedField].setError(result.message);
      }

      if (!result.isValid) {
        hasErrors = true;
        if (!firstErrorField) {
          firstErrorField = mappedField;
        }
      }
    }

    if (hasErrors) {
      if (firstErrorField && inputRefs.current[firstErrorField]) {
        inputRefs.current[firstErrorField]?.focus();
      }
      return;
    }

    // Submit to API
    try {
      const response = await authService.register(formData);
      // Handle success
    } catch (error) {
      console.error('Registration failed:', error);
    }
  };

  return (
    <form onSubmit={handleSubmit} className="max-w-md mx-auto space-y-4">
      {/* Email Field */}
      <div>
        <label className="block text-sm font-semibold mb-1">Email Address</label>
        <input
          ref={(el) => (inputRefs.current.email = el)}
          type="email"
          value={email}
          onChange={handleChange('email')}
          className={buildInputClass(emailValid)}
          placeholder="you@example.com"
        />
        {emailError && <p className="text-red-500 text-sm mt-1">{emailError}</p>}
      </div>

      {/* Password Field */}
      <div>
        <label className="block text-sm font-semibold mb-1">Password</label>
        <input
          ref={(el) => (inputRefs.current.password = el)}
          type="password"
          value={password}
          onChange={handleChange('password')}
          className={buildInputClass(passwordValid)}
          placeholder="At least 8 characters with mixed case and symbols"
        />
        {passwordError && <p className="text-red-500 text-sm mt-1">{passwordError}</p>}
      </div>

      {/* Confirm Password */}
      <div>
        <label className="block text-sm font-semibold mb-1">Confirm Password</label>
        <input
          ref={(el) => (inputRefs.current.confirmPassword = el)}
          type="password"
          value={confirmPassword}
          onChange={handleChange('confirmPassword')}
          className={buildInputClass(confirmPasswordValid)}
          placeholder="Re-enter your password"
        />
        {confirmPasswordError && <p className="text-red-500 text-sm mt-1">{confirmPasswordError}</p>}
      </div>

      {/* Full Name */}
      <div>
        <label className="block text-sm font-semibold mb-1">Full Name</label>
        <input
          ref={(el) => (inputRefs.current.fullName = el)}
          type="text"
          value={fullName}
          onChange={handleChange('fullName')}
          className={buildInputClass(fullNameValid)}
          placeholder="John Doe"
        />
        {fullNameError && <p className="text-red-500 text-sm mt-1">{fullNameError}</p>}
      </div>

      {/* Phone Number */}
      <div>
        <label className="block text-sm font-semibold mb-1">Phone Number (Optional)</label>
        <input
          ref={(el) => (inputRefs.current.phoneNumber = el)}
          type="tel"
          value={phoneNumber}
          onChange={handleChange('phoneNumber')}
          className={buildInputClass(phoneNumberValid)}
          placeholder="+1 (555) 000-0000"
        />
        {phoneNumberError && <p className="text-red-500 text-sm mt-1">{phoneNumberError}</p>}
      </div>

      {/* Company Name */}
      <div>
        <label className="block text-sm font-semibold mb-1">Company Name</label>
        <input
          ref={(el) => (inputRefs.current.companyName = el)}
          type="text"
          value={companyName}
          onChange={handleChange('companyName')}
          className={buildInputClass(companyNameValid)}
          placeholder="Your Company Inc."
        />
        {companyNameError && <p className="text-red-500 text-sm mt-1">{companyNameError}</p>}
      </div>

      <button
        type="submit"
        className="w-full bg-blue-600 text-white py-2 rounded-lg font-semibold hover:bg-blue-700"
      >
        Create Account
      </button>
    </form>
  );
}
```

---

# **PROTOCOL 3: Project Management Forms**

## **Purpose**
Validation for project creation, editing, and team management.

## **Validation Rules**

```typescript
const projectValidationRules: ValidationRule[] = [
  {
    field: 'Project Name',
    required: true,
    type: ValidationType.TEXT,
    min: 3,
    max: 100,
    sanitizer: (value) => value.trim(),
    errorMessage: 'Project name must be 3-100 characters'
  },
  {
    field: 'Project Description',
    required: false,
    type: ValidationType.TEXT,
    max: 500,
    sanitizer: (value) => value.trim(),
    errorMessage: 'Description cannot exceed 500 characters'
  },
  {
    field: 'Client Name',
    required: true,
    type: ValidationType.TEXT,
    min: 2,
    max: 100,
    sanitizer: (value) => value.trim(),
    errorMessage: 'Client name must be 2-100 characters'
  },
  {
    field: 'Budget Range',
    required: true,
    type: ValidationType.NUMBER_RANGE,
    min: 0,
    max: 1000000,
    unit: 'USD',
    dependencies: ['minBudget', 'maxBudget'],
    validator: (values) => {
      const [min, max] = values;
      return min < max && min >= 0 && max <= 1000000;
    },
    errorMessage: 'Minimum budget must be less than maximum budget'
  },
  {
    field: 'Deadline',
    required: true,
    type: ValidationType.DATE,
    validator: (value) => {
      const deadlineDate = new Date(value);
      const today = new Date();
      return deadlineDate > today;
    },
    errorMessage: 'Deadline must be in the future'
  },
  {
    field: 'Project Status',
    required: true,
    type: ValidationType.SELECT,
    allowedValues: ['planning', 'active', 'on-hold', 'completed'],
    errorMessage: 'Please select a valid project status'
  },
  {
    field: 'Team Members',
    required: true,
    type: ValidationType.CUSTOM,
    validator: (value) => Array.isArray(value) && value.length > 0,
    errorMessage: 'At least one team member must be assigned'
  }
];

const projectFieldMapping: FieldMappingConfig = {
  mapping: {
    'Project Name': 'name',
    'Project Description': 'description',
    'Client Name': 'clientName',
    'Budget Range': ['minBudget', 'maxBudget'],
    'Deadline': 'deadline',
    'Project Status': 'status',
    'Team Members': 'teamMembers'
  },
  grouping: {
    basic: ['name', 'description', 'clientName'],
    financial: ['minBudget', 'maxBudget'],
    timeline: ['deadline'],
    management: ['status', 'teamMembers']
  },
  hierarchy: {
    'name': 'root',
    'description': 'name',
    'clientName': 'name',
    'minBudget': 'name',
    'maxBudget': 'minBudget'
  }
};
```

---

# **PROTOCOL 4: Floor Plan Upload & Calibration**

## **Purpose**
Specialized validation for 2D floor plan uploads and AI calibration.

## **Validation Rules**

```typescript
const floorPlanValidationRules: ValidationRule[] = [
  {
    field: 'Floor Plan Image',
    required: true,
    type: ValidationType.FILE,
    validator: (file: File) => {
      if (!file) return false;
      const validTypes = ['image/jpeg', 'image/png', 'application/pdf'];
      const maxSize = 10 * 1024 * 1024; // 10MB
      return validTypes.includes(file.type) && file.size <= maxSize;
    },
    errorMessage: 'File must be JPG, PNG, or PDF (max 10MB)'
  },
  {
    field: 'Room Width',
    required: true,
    type: ValidationType.NUMBER,
    min: 0.5,
    max: 50,
    unit: 'meters',
    validator: (value) => value > 0 && value <= 50,
    errorMessage: 'Width must be between 0.5m and 50m',
    sanitizer: (value) => parseFloat(value.toFixed(2))
  },
  {
    field: 'Room Depth',
    required: true,
    type: ValidationType.NUMBER,
    min: 0.5,
    max: 50,
    unit: 'meters',
    validator: (value) => value > 0 && value <= 50,
    errorMessage: 'Depth must be between 0.5m and 50m',
    sanitizer: (value) => parseFloat(value.toFixed(2))
  },
  {
    field: 'Room Height',
    required: true,
    type: ValidationType.NUMBER,
    min: 2,
    max: 10,
    unit: 'meters',
    validator: (value) => value >= 2 && value <= 10,
    errorMessage: 'Height must be between 2m and 10m (standard ceiling)',
    sanitizer: (value) => parseFloat(value.toFixed(2))
  },
  {
    field: 'Calibration Reference',
    required: true,
    type: ValidationType.NUMBER,
    min: 0.1,
    max: 100,
    unit: 'meters',
    validator: (value) => value > 0,
    errorMessage: 'Calibration reference must be a positive number',
    sanitizer: (value) => parseFloat(value.toFixed(2))
  },
  {
    field: 'Wall Thickness',
    required: false,
    type: ValidationType.NUMBER,
    min: 0.05,
    max: 1,
    unit: 'meters',
    validator: (value) => !value || (value >= 0.05 && value <= 1),
    errorMessage: 'Wall thickness must be between 0.05m and 1m',
    sanitizer: (value) => value ? parseFloat(value.toFixed(3)) : 0.15
  },
  {
    field: 'Lighting Type',
    required: true,
    type: ValidationType.SELECT,
    allowedValues: ['natural', 'artificial', 'mixed'],
    errorMessage: 'Please select a lighting type'
  },
  {
    field: 'Surface Texture',
    required: false,
    type: ValidationType.SELECT,
    allowedValues: ['smooth', 'rough', 'glossy', 'matte'],
    errorMessage: 'Please select a valid surface texture'
  }
];

const floorPlanFieldMapping: FieldMappingConfig = {
  mapping: {
    'Floor Plan Image': 'imageFile',
    'Room Width': 'width',
    'Room Depth': 'depth',
    'Room Height': 'height',
    'Calibration Reference': 'calibrationDistance',
    'Wall Thickness': 'wallThickness',
    'Lighting Type': 'lightingType',
    'Surface Texture': 'texture'
  },
  grouping: {
    upload: ['imageFile'],
    dimensions: ['width', 'depth', 'height'],
    calibration: ['calibrationDistance'],
    environment: ['wallThickness', 'lightingType', 'texture']
  },
  hierarchy: {
    'imageFile': 'root',
    'width': 'imageFile',
    'depth': 'width',
    'height': 'depth',
    'calibrationDistance': 'imageFile',
    'wallThickness': 'calibrationDistance'
  }
};
```

---

# **PROTOCOL 5: Tile Selection & Placement**

## **Purpose**
Validation for tile catalog browsing and placement configuration.

## **Validation Rules**

```typescript
const tileSelectionValidationRules: ValidationRule[] = [
  {
    field: 'Tile Material',
    required: true,
    type: ValidationType.SELECT,
    allowedValues: ['ceramic', 'porcelain', 'stone', 'marble', 'glass', 'travertine'],
    errorMessage: 'Please select a valid tile material'
  },
  {
    field: 'Tile Width',
    required: true,
    type: ValidationType.NUMBER,
    min: 50,
    max: 1000,
    unit: 'mm',
    validator: (value) => value >= 50 && value <= 1000,
    errorMessage: 'Tile width must be between 50mm and 1000mm',
    sanitizer: (value) => parseFloat(value.toFixed(1))
  },
  {
    field: 'Tile Height',
    required: true,
    type: ValidationType.NUMBER,
    min: 50,
    max: 1000,
    unit: 'mm',
    validator: (value) => value >= 50 && value <= 1000,
    errorMessage: 'Tile height must be between 50mm and 1000mm',
    sanitizer: (value) => parseFloat(value.toFixed(1))
  },
  {
    field: 'Color',
    required: true,
    type: ValidationType.TEXT,
    min: 2,
    max: 50,
    sanitizer: (value) => value.trim(),
    errorMessage: 'Color name must be 2-50 characters'
  },
  {
    field: 'Finish',
    required: true,
    type: ValidationType.SELECT,
    allowedValues: ['glossy', 'matte', 'textured', 'polished'],
    errorMessage: 'Please select a valid finish type'
  },
  {
    field: 'Price Per Unit',
    required: true,
    type: ValidationType.NUMBER,
    min: 0,
    max: 10000,
    unit: 'USD',
    validator: (value) => value > 0 && value <= 10000,
    errorMessage: 'Price must be between $0 and $10,000',
    sanitizer: (value) => parseFloat(value.toFixed(2))
  },
  {
    field: 'Quantity',
    required: true,
    type: ValidationType.INTEGER,
    min: 1,
    max: 10000,
    validator: (value) => Number.isInteger(value) && value >= 1,
    errorMessage: 'Quantity must be a whole number between 1 and 10,000',
    sanitizer: (value) => Math.floor(value)
  },
  {
    field: 'Total Cost',
    required: false,
    type: ValidationType.NUMBER,
    validator: (value, formData) => {
      const unitPrice = formData.pricePerUnit || 0;
      const qty = formData.quantity || 0;
      const expected = unitPrice * qty;
      return Math.abs(value - expected) < 0.01; // Allow for rounding errors
    },
    errorMessage: 'Total cost calculation does not match',
    dependencies: ['pricePerUnit', 'quantity']
  }
];

const tileSelectionFieldMapping: FieldMappingConfig = {
  mapping: {
    'Tile Material': 'material',
    'Tile Width': 'tileWidth',
    'Tile Height': 'tileHeight',
    'Color': 'color',
    'Finish': 'finish',
    'Price Per Unit': 'pricePerUnit',
    'Quantity': 'quantity',
    'Total Cost': 'totalCost'
  },
  grouping: {
    properties: ['material', 'color', 'finish'],
    dimensions: ['tileWidth', 'tileHeight'],
    pricing: ['pricePerUnit', 'quantity', 'totalCost']
  }
};
```

---

# **PROTOCOL 6: Quote & Material List Generation**

## **Purpose**
Validation for quote generation and cost calculations.

## **Validation Rules**

```typescript
const quoteValidationRules: ValidationRule[] = [
  {
    field: 'Quote Title',
    required: true,
    type: ValidationType.TEXT,
    min: 5,
    max: 100,
    sanitizer: (value) => value.trim(),
    errorMessage: 'Quote title must be 5-100 characters'
  },
  {
    field: 'Client Name',
    required: true,
    type: ValidationType.TEXT,
    min: 2,
    max: 100,
    sanitizer: (value) => value.trim(),
    errorMessage: 'Client name must be 2-100 characters'
  },
  {
    field: 'Client Email',
    required: true,
    type: ValidationType.EMAIL,
    sanitizer: (value) => value.toLowerCase().trim(),
    errorMessage: 'Please enter a valid email address'
  },
  {
    field: 'Material Cost',
    required: true,
    type: ValidationType.NUMBER,
    min: 0,
    max: 1000000,
    unit: 'USD',
    validator: (value) => value >= 0 && value <= 1000000,
    errorMessage: 'Material cost must be between $0 and $1,000,000',
    sanitizer: (value) => parseFloat(value.toFixed(2))
  },
  {
    field: 'Labor Cost',
    required: true,
    type: ValidationType.NUMBER,
    min: 0,
    max: 1000000,
    unit: 'USD',
    validator: (value) => value >= 0 && value <= 1000000,
    errorMessage: 'Labor cost must be between $0 and $1,000,000',
    sanitizer: (value) => parseFloat(value.toFixed(2))
  },
  {
    field: 'Tax Rate',
    required: true,
    type: ValidationType.NUMBER,
    min: 0,
    max: 100,
    unit: '%',
    validator: (value) => value >= 0 && value <= 100,
    errorMessage: 'Tax rate must be between 0% and 100%',
    sanitizer: (value) => parseFloat(value.toFixed(2))
  },
  {
    field: 'Discount',
    required: false,
    type: ValidationType.NUMBER,
    min: 0,
    max: 100,
    unit: '%',
    validator: (value) => !value || (value >= 0 && value <= 100),
    errorMessage: 'Discount must be between 0% and 100%',
    sanitizer: (value) => value ? parseFloat(value.toFixed(2)) : 0
  },
  {
    field: 'Quote Validity Days',
    required: true,
    type: ValidationType.INTEGER,
    min: 1,
    max: 365,
    unit: 'days',
    validator: (value) => Number.isInteger(value) && value >= 1 && value <= 365,
    errorMessage: 'Quote validity must be between 1 and 365 days',
    sanitizer: (value) => Math.floor(value)
  }
];

const quoteFieldMapping: FieldMappingConfig = {
  mapping: {
    'Quote Title': 'title',
    'Client Name': 'clientName',
    'Client Email': 'clientEmail',
    'Material Cost': 'materialCost',
    'Labor Cost': 'laborCost',
    'Tax Rate': 'taxRate',
    'Discount': 'discount',
    'Quote Validity Days': 'validityDays'
  },
  grouping: {
    header: ['title', 'clientName', 'clientEmail'],
    costs: ['materialCost', 'laborCost'],
    adjustments: ['taxRate', 'discount'],
    terms: ['validityDays']
  }
};
```

---

# **PROTOCOL 7: Collaboration & Sharing Forms**

## **Purpose**
Validation for team collaboration and client sharing features.

```typescript
const collaborationValidationRules: ValidationRule[] = [
  {
    field: 'Team Member Email',
    required: true,
    type: ValidationType.EMAIL,
    sanitizer: (value) => value.toLowerCase().trim(),
    errorMessage: 'Please enter a valid email address'
  },
  {
    field: 'Member Role',
    required: true,
    type: ValidationType.SELECT,
    allowedValues: ['viewer', 'editor', 'admin'],
    errorMessage: 'Please select a valid team role'
  },
  {
    field: 'Share Link Expiry',
    required: true,
    type: ValidationType.DATE,
    validator: (value) => {
      const expiryDate = new Date(value);
      const today = new Date();
      return expiryDate > today;
    },
    errorMessage: 'Share link expiry must be in the future'
  },
  {
    field: 'Comment',
    required: false,
    type: ValidationType.TEXT,
    max: 500,
    sanitizer: (value) => value.trim(),
    errorMessage: 'Comment cannot exceed 500 characters'
  },
  {
    field: 'Allow Downloads',
    required: true,
    type: ValidationType.CUSTOM,
    validator: (value) => typeof value === 'boolean',
    errorMessage: 'Please specify download permissions'
  }
];

const collaborationFieldMapping: FieldMappingConfig = {
  mapping: {
    'Team Member Email': 'memberEmail',
    'Member Role': 'role',
    'Share Link Expiry': 'expiryDate',
    'Comment': 'comment',
    'Allow Downloads': 'allowDownloads'
  },
  grouping: {
    member: ['memberEmail', 'role'],
    permissions: ['allowDownloads', 'expiryDate'],
    communication: ['comment']
  }
};
```

---

# **PROTOCOL 8: Multi-Step Wizard Validation**

## **Purpose**
Validation for sequential multi-step forms (project creation wizard).

```typescript
// ============================================================================
// MULTI-STEP FORM STATE MANAGEMENT
// ============================================================================

interface WizardStep {
  id: string;
  title: string;
  description: string;
  validationRules: ValidationRule[];
  fieldMapping: FieldMappingConfig;
  isComplete: boolean;
}

interface WizardState {
  currentStep: number;
  steps: WizardStep[];
  formData: Record<string, any>;
  stepsCompleted: boolean[];
  canProceed: boolean;
  canGoBack: boolean;
}

// ============================================================================
// WIZARD VALIDATION ENGINE
// ============================================================================

class WizardValidationEngine {
  static validateStep(
    step: WizardStep,
    formData: Record<string, any>,
    validationSetters: ValidationSettersMap
  ): { isValid: boolean; errors: string[] } {
    const errors: string[] = [];
    let isValid = true;

    for (const rule of step.validationRules) {
      const mappedField = step.fieldMapping.mapping[rule.field];
      const value = Array.isArray(mappedField)
        ? [formData[mappedField[0]], formData[mappedField[1]]]
        : formData[mappedField];

      const result = ValidationStrategyEngine.validate(value, rule);

      if (!result.isValid) {
        isValid = false;
        errors.push(result.message);

        // Update validation setter
        const fieldName = Array.isArray(mappedField) ? mappedField[0] : mappedField;
        if (validationSetters[fieldName]) {
          validationSetters[fieldName].setValid(false);
          validationSetters[fieldName].setError(result.message);
        }
      }
    }

    return { isValid, errors };
  }

  static canProceedToNextStep(
    currentStep: number,
    stepsCompleted: boolean[]
  ): boolean {
    return stepsCompleted[currentStep] === true;
  }

  static getNextIncompleteStep(stepsCompleted: boolean[]): number {
    return stepsCompleted.findIndex(completed => !completed);
  }
}

// ============================================================================
// EXAMPLE: PROJECT CREATION WIZARD (4 STEPS)
// ============================================================================

const projectWizardSteps: WizardStep[] = [
  {
    id: 'step1',
    title: 'Project Details',
    description: 'Create your project and assign details',
    validationRules: projectValidationRules.slice(0, 3), // Name, Description, Client
    fieldMapping: projectFieldMapping,
    isComplete: false
  },
  {
    id: 'step2',
    title: 'Floor Plan',
    description: 'Upload and calibrate your 2D floor plan',
    validationRules: floorPlanValidationRules,
    fieldMapping: floorPlanFieldMapping,
    isComplete: false
  },
  {
    id: 'step3',
    title: 'Tile Selection',
    description: 'Choose tiles for your project',
    validationRules: tileSelectionValidationRules,
    fieldMapping: tileSelectionFieldMapping,
    isComplete: false
  },
  {
    id: 'step4',
    title: 'Quote & Summary',
    description: 'Generate quote and review',
    validationRules: quoteValidationRules.slice(0, 3), // Quote Title, Client, Email
    fieldMapping: quoteFieldMapping,
    isComplete: false
  }
];

// ============================================================================
// WIZARD COMPONENT PATTERN
// ============================================================================

function ProjectCreationWizard() {
  const [currentStep, setCurrentStep] = useState(0);
  const [stepsCompleted, setStepsCompleted] = useState<boolean[]>(
    new Array(projectWizardSteps.length).fill(false)
  );
  const [formData, setFormData] = useState({});

  const handleNextStep = async () => {
    const step = projectWizardSteps[currentStep];
    const validation = WizardValidationEngine.validateStep(
      step,
      formData,
      validationSetters
    );

    if (validation.isValid) {
      // Mark step as complete
      const newStepsCompleted = [...stepsCompleted];
      newStepsCompleted[currentStep] = true;
      setStepsCompleted(newStepsCompleted);

      // Move to next step
      if (currentStep < projectWizardSteps.length - 1) {
        setCurrentStep(currentStep + 1);
      }
    } else {
      console.log('Validation errors:', validation.errors);
    }
  };

  const handlePreviousStep = () => {
    if (currentStep > 0) {
      setCurrentStep(currentStep - 1);
    }
  };

  const handleSkipStep = () => {
    // Allow skipping optional steps
    setCurrentStep(currentStep + 1);
  };

  return (
    <div className="wizard-container">
      {/* Step Indicator */}
      <div className="step-indicator">
        {projectWizardSteps.map((step, index) => (
          <div
            key={step.id}
            className={`step ${index === currentStep ? 'active' : ''} ${
              stepsCompleted[index] ? 'completed' : ''
            }`}
          >
            {index + 1}
          </div>
        ))}
      </div>

      {/* Current Step Content */}
      <div className="step-content">
        <h2>{projectWizardSteps[currentStep].title}</h2>
        <p>{projectWizardSteps[currentStep].description}</p>
        {/* Render form for current step */}
      </div>

      {/* Navigation Buttons */}
      <div className="step-navigation">
        <button
          onClick={handlePreviousStep}
          disabled={currentStep === 0}
          className="btn-secondary"
        >
          ← Back
        </button>
        <button
          onClick={handleSkipStep}
          className="btn-tertiary"
        >
          Skip
        </button>
        <button
          onClick={handleNextStep}
          className="btn-primary"
        >
          {currentStep === projectWizardSteps.length - 1 ? 'Complete' : 'Next'} →
        </button>
      </div>

      {/* Progress Bar */}
      <div className="progress-bar">
        <div
          className="progress-fill"
          style={{ width: `${((currentStep + 1) / projectWizardSteps.length) * 100}%` }}
        />
      </div>
    </div>
  );
}
```

---

# **PROTOCOL 9: Real-Time Collaborative Validation**

## **Purpose**
Validation with WebSocket support for live collaboration.

```typescript
// ============================================================================
// REAL-TIME VALIDATION WITH WEBSOCKET
// ============================================================================

interface CollaborativeValidationEvent {
  type: 'fieldValidation' | 'formValidation' | 'userActivity';
  fieldName: string;
  value: any;
  validationResult: ValidationResult;
  userId: string;
  timestamp: number;
  sessionId: string;
}

class RealtimeValidationManager {
  private ws: WebSocket | null = null;
  private validationCache: Map<string, ValidationResult> = new Map();
  private debounceTimer: NodeJS.Timeout | null = null;
  private debounceDelay = 300; // ms

  constructor(wsUrl: string) {
    this.connectWebSocket(wsUrl);
  }

  connectWebSocket(url: string) {
    this.ws = new WebSocket(url);

    this.ws.onmessage = (event) => {
      const message: CollaborativeValidationEvent = JSON.parse(event.data);
      this.handleValidationEvent(message);
    };
  }

  // Debounced real-time validation
  validateFieldRealtime(
    fieldName: string,
    value: any,
    rule: ValidationRule,
    onValidationResult: (result: ValidationResult) => void
  ) {
    // Clear previous timer
    if (this.debounceTimer) {
      clearTimeout(this.debounceTimer);
    }

    // Debounce validation
    this.debounceTimer = setTimeout(() => {
      const result = ValidationStrategyEngine.validate(value, rule);
      
      // Cache result
      this.validationCache.set(fieldName, result);

      // Send to server
      if (this.ws && this.ws.readyState === WebSocket.OPEN) {
        const event: CollaborativeValidationEvent = {
          type: 'fieldValidation',
          fieldName,
          value,
          validationResult: result,
          userId: getCurrentUserId(),
          timestamp: Date.now(),
          sessionId: getSessionId()
        };

        this.ws.send(JSON.stringify(event));
      }

      // Update UI
      onValidationResult(result);
    }, this.debounceDelay);
  }

  private handleValidationEvent(event: CollaborativeValidationEvent) {
    // Handle incoming validation events from other users
    console.log(`User ${event.userId} validated ${event.fieldName}:`, event.validationResult);

    // Broadcast to other listeners if needed
    document.dispatchEvent(
      new CustomEvent('collaborativeValidation', { detail: event })
    );
  }

  getValidationCache(): Map<string, ValidationResult> {
    return this.validationCache;
  }

  clearCache() {
    this.validationCache.clear();
  }

  disconnect() {
    if (this.ws) {
      this.ws.close();
    }
  }
}
```

---

# **PROTOCOL 10: Advanced 3D Parameter Validation**

## **Purpose**
Specialized validation for 3D geometric and rendering parameters.

```typescript
// ============================================================================
// 3D GEOMETRIC VALIDATION RULES
// ============================================================================

const validation3DRules: ValidationRule[] = [
  {
    field: 'Tile Placement X',
    required: true,
    type: ValidationType.NUMBER,
    min: 0,
    max: 50,
    unit: 'meters',
    validator: (value) => value >= 0 && value <= 50,
    errorMessage: 'X position must be between 0m and 50m',
    sanitizer: (value) => parseFloat(value.toFixed(3))
  },
  {
    field: 'Tile Placement Y',
    required: true,
    type: ValidationType.NUMBER,
    min: 0,
    max: 10,
    unit: 'meters',
    validator: (value) => value >= 0 && value <= 10,
    errorMessage: 'Y position (height) must be between 0m and 10m',
    sanitizer: (value) => parseFloat(value.toFixed(3))
  },
  {
    field: 'Tile Placement Z',
    required: true,
    type: ValidationType.NUMBER,
    min: 0,
    max: 50,
    unit: 'meters',
    validator: (value) => value >= 0 && value <= 50,
    errorMessage: 'Z position must be between 0m and 50m',
    sanitizer: (value) => parseFloat(value.toFixed(3))
  },
  {
    field: 'Tile Rotation X',
    required: true,
    type: ValidationType.NUMBER,
    min: 0,
    max: 360,
    unit: 'degrees',
    validator: (value) => value >= 0 && value <= 360,
    errorMessage: 'Rotation must be between 0° and 360°',
    sanitizer: (value) => parseFloat(value.toFixed(1)) % 360
  },
  {
    field: 'Tile Rotation Y',
    required: true,
    type: ValidationType.NUMBER,
    min: 0,
    max: 360,
    unit: 'degrees',
    validator: (value) => value >= 0 && value <= 360,
    errorMessage: 'Rotation must be between 0° and 360°',
    sanitizer: (value) => parseFloat(value.toFixed(1)) % 360
  },
  {
    field: 'Tile Rotation Z',
    required: true,
    type: ValidationType.NUMBER,
    min: 0,
    max: 360,
    unit: 'degrees',
    validator: (value) => value >= 0 && value <= 360,
    errorMessage: 'Rotation must be between 0° and 360°',
    sanitizer: (value) => parseFloat(value.toFixed(1)) % 360
  },
  {
    field: 'Camera FOV',
    required: true,
    type: ValidationType.NUMBER,
    min: 15,
    max: 120,
    unit: 'degrees',
    validator: (value) => value >= 15 && value <= 120,
    errorMessage: 'Field of view must be between 15° and 120°',
    sanitizer: (value) => parseFloat(value.toFixed(1))
  },
  {
    field: 'Light Intensity',
    required: true,
    type: ValidationType.NUMBER,
    min: 0,
    max: 2,
    unit: 'intensity',
    validator: (value) => value >= 0 && value <= 2,
    errorMessage: 'Light intensity must be between 0 and 2',
    sanitizer: (value) => parseFloat(value.toFixed(2))
  },
  {
    field: 'Shadow Quality',
    required: true,
    type: ValidationType.SELECT,
    allowedValues: ['low', 'medium', 'high', 'ultra'],
    errorMessage: 'Please select a valid shadow quality'
  },
  {
    field: 'Render Resolution',
    required: true,
    type: ValidationType.SELECT,
    allowedValues: ['720p', '1080p', '1440p', '4K'],
    errorMessage: 'Please select a valid render resolution'
  }
];

const validation3DFieldMapping: FieldMappingConfig = {
  mapping: {
    'Tile Placement X': 'positionX',
    'Tile Placement Y': 'positionY',
    'Tile Placement Z': 'positionZ',
    'Tile Rotation X': 'rotationX',
    'Tile Rotation Y': 'rotationY',
    'Tile Rotation Z': 'rotationZ',
    'Camera FOV': 'cameraFOV',
    'Light Intensity': 'lightIntensity',
    'Shadow Quality': 'shadowQuality',
    'Render Resolution': 'renderResolution'
  },
  grouping: {
    position: ['positionX', 'positionY', 'positionZ'],
    rotation: ['rotationX', 'rotationY', 'rotationZ'],
    camera: ['cameraFOV'],
    lighting: ['lightIntensity', 'shadowQuality'],
    rendering: ['renderResolution']
  },
  hierarchy: {
    'positionX': 'root',
    'positionY': 'positionX',
    'positionZ': 'positionY',
    'rotationX': 'root',
    'cameraFOV': 'root'
  }
};

// ============================================================================
// 3D VALIDATION SPECIALIZED ENGINE
// ============================================================================

class Validation3DEngine {
  // Validate tile is not outside room bounds
  static validateTileInBounds(
    position: { x: number; y: number; z: number },
    tileSize: { width: number; height: number },
    roomDimensions: { width: number; depth: number; height: number }
  ): boolean {
    const maxX = roomDimensions.width - tileSize.width;
    const maxZ = roomDimensions.depth - tileSize.height;
    const maxY = roomDimensions.height;

    return (
      position.x >= 0 &&
      position.x <= maxX &&
      position.z >= 0 &&
      position.z <= maxZ &&
      position.y >= 0 &&
      position.y <= maxY
    );
  }

  // Validate no tile overlap
  static validateNoOverlap(
    tile1: { position: { x: number; z: number }; size: { width: number; height: number } },
    tile2: { position: { x: number; z: number }; size: { width: number; height: number } }
  ): boolean {
    return !(
      tile1.position.x < tile2.position.x + tile2.size.width &&
      tile1.position.x + tile1.size.width > tile2.position.x &&
      tile1.position.z < tile2.position.z + tile2.size.height &&
      tile1.position.z + tile1.size.height > tile2.position.z
    );
  }

  // Validate camera position
  static validateCameraPosition(
    position: { x: number; y: number; z: number },
    roomDimensions: { width: number; depth: number; height: number }
  ): boolean {
    const padding = 1; // 1 meter from walls
    return (
      position.x > -padding &&
      position.x < roomDimensions.width + padding &&
      position.y > 0 &&
      position.y < roomDimensions.height + 2 &&
      position.z > -padding &&
      position.z < roomDimensions.depth + padding
    );
  }

  // Validate texture coordinates
  static validateTextureMapped(
    uvStart: { u: number; v: number },
    uvEnd: { u: number; v: number }
  ): boolean {
    return (
      uvStart.u >= 0 &&
      uvStart.u <= 1 &&
      uvStart.v >= 0 &&
      uvStart.v <= 1 &&
      uvEnd.u >= uvStart.u &&
      uvEnd.u <= 1 &&
      uvEnd.v >= uvStart.v &&
      uvEnd.v <= 1
    );
  }
}
```

---

## 📚 **IMPLEMENTATION QUICK START CHECKLIST**

### **For Each New Form/Domain:**

1. ✅ **Define Validation Rules**
   - Copy relevant protocol
   - Customize field names and constraints
   - Add sanitizers and validators

2. ✅ **Create Field Mapping**
   - Map UI labels to formData properties
   - Add grouping for related fields
   - Define hierarchy if needed

3. ✅ **Setup State Management**
   - Create useState for each field
   - Create error message states
   - Create input refs for auto-focus

4. ✅ **Implement Dependency Injection**
   - Create validationSetters object AFTER all useState
   - Map each field to its setters

5. ✅ **Add Submit Handler**
   - Use handleSubmit pattern from Protocol 1
   - Implement auto-focus for first error
   - Call API after validation passes

6. ✅ **Apply CSS Decorator**
   - Use buildInputClass() for styling
   - Display error messages
   - Show validation feedback

---

## 🎯 **Protocol Selection Guide**

| Form Type | Protocol | When to Use |
|-----------|----------|------------|
| User registration/login | Protocol 2 | Authentication pages |
| Project creation/editing | Protocol 3 | Project management |
| Floor plan upload | Protocol 4 | File upload forms |
| Tile selection | Protocol 5 | Tile browsing |
| Quote generation | Protocol 6 | Export/download |
| Team sharing | Protocol 7 | Collaboration features |
| Multi-step projects | Protocol 8 | Complex workflows |
| Real-time editing | Protocol 9 | Live collaboration |
| 3D parameter tuning | Protocol 10 | 3D viewer settings |

---

This is a **comprehensive, production-ready validation system** for your entire application! 🚀