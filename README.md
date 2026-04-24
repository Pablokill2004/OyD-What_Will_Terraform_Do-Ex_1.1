# Task 1 — Initialize and validate

Paste the output of terraform validate in your submission. If it fails, fix it and explain what was wrong.

![alt text](terraformValidateERROR.png)

## Error
Había un error de sintaxis con el simbolo `<` al final de la linea 7.

![alt text](terraformValidate.png)

Despues de ese arreglo ya se configuro correctamente.

# Task 2 — Read de plan

- **How many resources will be created, changed, or destroyed?**
```
Plan: 1 to add, 0 to change, 0 to destroy.
```


- **What does the + symbol next to each attribute mean?**

Cualquier atributo que contenga un `+` significa que fue añadido.

- **Find one attribute in the plan marked as (known after apply). Why can't Terraform know that value before apply?**

**Atributo:** `arn` (o `id`).
**Razón:** Terraform no puede conocer este valor de antemano porque es AWS quien lo genera y asigna dinámicamente *solo después* de que el recurso se crea realmente en la nube.

# Task 3 — Predict and Modify


**Diff Section:**
![alt text](image.png)

**Respuestas a las preguntas:**
- **Did Terraform propose to destroy and recreate the bucket, or update it in place?**

  Según el output, Terraform propone **crearlo desde cero** (porque dice `# aws_s3_bucket.exercise will be created` y `Plan: 1 to add`).

- **Why does that distinction matter?**
  
  Importa mucho ya que **destruir y recrear** un recurso como un bucket o una base de datos significa perder toda la información almacenada en él y causar tiempo de inactividad (downtime). En cambio, un **update in place** solo ajusta las configuraciones sin interrumpir o eliminar el recurso y sus datos existentes.


## Task 4 — State reasoning

You have not run terraform apply. 

- Does a `.tfstate` file exist in this directory? Run ls -la and check. 

![alt text](image-1.png)

Podemos ver que aun no está creado.

Answer:

- **What does the absence (or presence) of the state file tell you about the relationship between plan and state?**

Si no existe el archivo `.tfstate`, Terraform todavía no tiene un registro del estado real de la infraestructura, así que `plan` solo compara *nuestra configuración con lo que espera crear*. Cuando sí existe, `plan` usa ese estado para calcular con precisión qué cambiar, agregar o destruir.

