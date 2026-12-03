# 📝 Forms & Zod schemas

**react-hook-form** for state, **Zod** for validation, `@hookform/resolvers` to join them. The schema
is the single source of truth: it validates *and* it types the form.

## The schema

One schema per form, in the form's `schemas/` folder, built from shared validators:

```typescript
// schemas/signInSchema.ts
import { z } from 'zod';

import { email, newPassword } from '~modules/form/validators';

export const signInSchema = z.object({
    userName: email,
    password: newPassword,
});

export type SignInFormValues = z.input<typeof signInSchema>;
export type SignInFormOutput = z.output<typeof signInSchema>;
```

Always derive the types from the schema — never declare them by hand, or the two drift the first
time a field is added. A schema has **two** types:

- `z.input` — what the fields hold while the user types. Fields are typed with this.
- `z.output` (the same as `z.infer`) — what `handleSubmit` receives after validation.

They differ as soon as a validator trims, transforms or has a `.default()` — `phoneNumber` below
turns `'777 123 456'` into `'777123456'`. Using one type for both only works until it doesn't.

## Shared validators

Field-level rules live once in `modules/form/validators` and are composed per form. Writing
`z.email()` inline is how two screens end up disagreeing about what an email is.

```typescript
export const required = z.string({ error: formError.required }).trim();

export const requiredNonEmpty = required.pipe(z.string().min(1, { error: formError.required }));

export const email = required.pipe(z.email({ error: formError.email }));

export const phoneNumber = z
    .string()
    .transform(removeSpaces)
    .refine(value => value.length === 0 || phoneNumberRegex.test(value), { error: formError.phoneNumber });
```

Compose with `.pipe()` so each validator stays a single rule, and use `.refine()` / `.superRefine()`
for anything that needs more than one field. Conditional forms use `z.discriminatedUnion()` rather
than a pile of optional fields.

This is the Zod 4 API. Zod 3 code still around uses `required_error` / `invalid_type_error` (both
removed — the single `error` param covers them) and `z.string().email()` (deprecated in favour of
`z.email()`).

### Error messages are translation keys

A validator stores a **key**, not a sentence. The resolver translates it at render time, so the same
schema works in every language and errors can be asserted in tests:

```typescript
export const formError = {
    required: 'form.error.required',
    email: 'form.error.email',
    phoneNumber: 'form.error.phoneNumber',
} as const satisfies Record<string, MessageKey>;
```

The `satisfies Record<string, MessageKey>` is what makes a typo a compile error instead of a missing
translation in production.

## Creating the form

The screen owns the form instance; a shared hook owns the defaults. `useAppForm` wires the localized
resolver and the validation mode, and infers both types from the schema:

```typescript
// modules/form/hooks/useAppForm.ts
type FormSchema = z.ZodType<FieldValues, FieldValues>;

type AppFormOptions<TSchema extends FormSchema> = Omit<
    UseFormProps<z.input<TSchema>, unknown, z.output<TSchema>>,
    'resolver'
>;

export const useAppForm = <TSchema extends FormSchema>(schema: TSchema, options?: AppFormOptions<TSchema>) => {
    const resolver = useLocalizedResolver(schema);

    return useForm<z.input<TSchema>, unknown, z.output<TSchema>>({
        mode: 'onTouched',
        ...options,
        resolver,
    });
};
```

- **The screen gets the instance back.** `handleSubmit`, `setError`, `reset` and `formState` are
  right there — no extra component just to reach them through context.
- **`mode: 'onTouched'`** — a field is first validated when the user leaves it, then on every change
  until it is valid. `onChange` would flag an email as invalid after the first letter and re-render
  on every keystroke.
- **`resolver` comes last**, so options cannot replace it by accident.

The localized resolver wraps `zodResolver` and maps every message key through `react-intl` before
handing errors back, so no field component has to think about translation. Type it as
`Resolver<z.input<TSchema>, unknown, z.output<TSchema>>` so it keeps both sides.

`Form` is only the provider, so fields and nested components can reach the form:

```tsx
interface FormProps<TValues extends FieldValues, TOutput> {
    form: UseFormReturn<TValues, unknown, TOutput>;
    children: ReactNode;
}

export const Form = <TValues extends FieldValues, TOutput>({ form, children }: FormProps<TValues, TOutput>) => (
    <FormProvider {...form}>{children}</FormProvider>
);
```

Put together:

```tsx
export const SignInForm = () => {
    const form = useAppForm(signInSchema, { defaultValues: { userName: '', password: '' } });
    const onSubmit = useSignInSubmit(form);

    return (
        <Form form={form}>
            <TextField<SignInFormValues> name='userName' label={formatMessage({ id: 'signIn.email' })} />
            <PasswordField<SignInFormValues> name='password' />
            <Button onPress={form.handleSubmit(onSubmit)} loading={form.formState.isSubmitting}>
                <FormattedMessage id='signIn.submit' />
            </Button>
        </Form>
    );
};
```

`defaultValues` is checked against `z.input` of the schema, and `onSubmit` receives
`SignInFormOutput`.

## Field components

Fields live in `modules/form/components/fields` and follow one shape:

```tsx
export interface TextFieldProps<TFormValues extends FieldValues> extends Omit<TextInputProps, 'name'> {
    name: Path<TFormValues>;
    required?: boolean;
}

export const TextField = <TFormValues extends FieldValues>({
    name,
    required = false,
    disabled,
    ...props
}: TextFieldProps<TFormValues>) => {
    const { control, formState: { isSubmitting } } = useFormContext<TFormValues>();
    const { field, fieldState: { error } } = useController<TFormValues>({ control, name, disabled });

    return (
        <TextInput
            {...props}
            {...field}
            error={error}
            required={required}
            disabled={Boolean(field.disabled || isSubmitting || disabled)}
        />
    );
};
```

What every field must do:

- Be **generic over `TFormValues`**, with `name: Path<TFormValues>` — so a renamed schema field is a
  type error, not a silently dead input. Pass the schema's `z.input` type: `TextField<SignInFormValues>`.
- Read the form through `useFormContext()`, register through `useController()`. Never take `control`
  as a prop.
- **Forward `onBlur`.** `{...field}` carries it, and the presentational input must call it — without
  it `onTouched` never marks the field as touched and no error shows before submit.
- **Disable itself while submitting** (`isSubmitting`), so a double tap cannot double submit.
- Pass `error` down to the presentational input; the field decides nothing about how the error looks.

Keep the presentational input (`TextInput`) separate from the connected field (`TextField`). The
input knows about styling and layout; the field knows about the form. That split is what lets the
same input appear outside a form.

## Submitting

Submission is a hook, not an inline handler — see
[Components & hooks](./components-and-hooks.md#submission-hooks-own-the-side-effects). The hook
returns the handler for `handleSubmit` and receives `setError` from the screen's form instance. Map
server errors onto the form via `setError('root', …)` so failures land where the user is looking.

Return a promise from the handler. `isSubmitting` stays `true` until it settles, which is what keeps
the fields and the button disabled for the whole request.

## Rules

- ❌ Never call `useForm` directly — `useAppForm` keeps the resolver and the validation mode the same
  everywhere.
- ❌ Never validate by hand alongside a schema — the schema is the only validator.
- ❌ Never hardcode an error message; store a translation key.
- ❌ Never pass `control` through props when `useFormContext()` is available.
- ✅ Type fields with `z.input` and submitted data with `z.output`.
- ✅ Put reusable field rules in `validators`, not in the screen's schema.
