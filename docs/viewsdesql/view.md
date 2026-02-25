---
id: view
title: Vview SQL
sidebar_label: view SQL
description: documentacion
---

import CodeBlock from '@theme/CodeBlock';



## 1. Usuarios con Ingresos

<CodeBlock language="sql" title="juan_carmona_view_users_with_income">
{`CREATE OR REPLACE
ALGORITHM = UNDEFINED VIEW \`db_andrescortes\`.\`juan_carmona_view_users_with_income\` AS
select
    \`db_andrescortes\`.\`users\`.\`id\` AS \`id\`,
    \`db_andrescortes\`.\`users\`.\`first_name\` AS \`first_name\`,
    \`db_andrescortes\`.\`users\`.\`last_name\` AS \`last_name\`,
    \`db_andrescortes\`.\`users\`.\`profession\` AS \`profession\`,
    \`db_andrescortes\`.\`users\`.\`monthly_income\` AS \`monthly_income\`
from
    \`db_andrescortes\`.\`users\`
where
    (\`db_andrescortes\`.\`users\`.\`monthly_income\` > 0);`}
</CodeBlock>

## 2. Perfil Completo de Usuario


<CodeBlock language="sql" title="juan_carmona_view_user_profile">
{`CREATE OR REPLACE
ALGORITHM = UNDEFINED VIEW \`db_andrescortes\`.\`juan_carmona_view_user_profile\` AS
select
    concat(\`db_andrescortes\`.\`users\`.\`first_name\`, ' ', \`db_andrescortes\`.\`users\`.\`last_name\`) AS \`full_name\`,
    \`db_andrescortes\`.\`users\`.\`document_type\` AS \`document_type\`,
    \`db_andrescortes\`.\`users\`.\`document_number\` AS \`document_number\`,
    timestampdiff(YEAR, \`db_andrescortes\`.\`users\`.\`birth_date\`, curdate()) AS \`age\`,
    \`db_andrescortes\`.\`users\`.\`profession\` AS \`profession\`,
    \`db_andrescortes\`.\`users\`.\`education_level\` AS \`education_level\`,
    \`db_andrescortes\`.\`users\`.\`company\` AS \`company\`,
    \`db_andrescortes\`.\`users\`.\`monthly_income\` AS \`monthly_income\`,
    \`db_andrescortes\`.\`users\`.\`city\` AS \`city\`,
    \`db_andrescortes\`.\`users\`.\`country\` AS \`country\`
from
    \`db_andrescortes\`.\`users\`;`}
</CodeBlock>

## 3. Información de Contacto


<CodeBlock language="sql" title="juan_carmona_view_user_contacts">
{`CREATE OR REPLACE
ALGORITHM = UNDEFINED VIEW \`db_andrescortes\`.\`juan_carmona_view_user_contacts\` AS
select
    concat(\`db_andrescortes\`.\`users\`.\`first_name\`, ' ', \`db_andrescortes\`.\`users\`.\`last_name\`) AS \`full_name\`,
    \`db_andrescortes\`.\`users\`.\`email\` AS \`email\`,
    coalesce(\`db_andrescortes\`.\`users\`.\`mobile\`, \`db_andrescortes\`.\`users\`.\`phone\`, 'Sin teléfono') AS \`contact_number\`,
    \`db_andrescortes\`.\`users\`.\`address\` AS \`address\`,
    \`db_andrescortes\`.\`users\`.\`city\` AS \`city\`,
    \`db_andrescortes\`.\`users\`.\`state\` AS \`state\`,
    \`db_andrescortes\`.\`users\`.\`country\` AS \`country\`
from
    \`db_andrescortes\`.\`users\`;`}
</CodeBlock>

## 4. Resumen Demográfico


<CodeBlock language="sql" title="juan_carmona_view_demographic_summary">
{`CREATE OR REPLACE
ALGORITHM = UNDEFINED VIEW \`db_andrescortes\`.\`juan_carmona_view_demographic_summary\` AS
select
    concat(\`db_andrescortes\`.\`users\`.\`first_name\`, ' ', \`db_andrescortes\`.\`users\`.\`last_name\`) AS \`full_name\`,
    timestampdiff(YEAR, \`db_andrescortes\`.\`users\`.\`birth_date\`, curdate()) AS \`age\`,
    \`db_andrescortes\`.\`users\`.\`gender\` AS \`gender\`,
    \`db_andrescortes\`.\`users\`.\`marital_status\` AS \`marital_status\`,
    \`db_andrescortes\`.\`users\`.\`education_level\` AS \`education_level\`,
    \`db_andrescortes\`.\`users\`.\`city\` AS \`city\`,
    \`db_andrescortes\`.\`users\`.\`country\` AS \`country\`
from
    \`db_andrescortes\`.\`users\`;`}
</CodeBlock>

## 5. Usuarios Adultos


<CodeBlock language="sql" title="juan_carmona_view_adult_users">
{`CREATE OR REPLACE
ALGORITHM = UNDEFINED VIEW \`db_andrescortes\`.\`juan_carmona_view_adult_users\` AS
select
    \`db_andrescortes\`.\`users\`.\`id\` AS \`id\`,
    \`db_andrescortes\`.\`users\`.\`first_name\` AS \`first_name\`,
    \`db_andrescortes\`.\`users\`.\`last_name\` AS \`last_name\`,
    \`db_andrescortes\`.\`users\`.\`document_type\` AS \`document_type\`,
    \`db_andrescortes\`.\`users\`.\`document_number\` AS \`document_number\`,
    \`db_andrescortes\`.\`users\`.\`city\` AS \`city\`,
    \`db_andrescortes\`.\`users\`.\`country\` AS \`country\`,
    timestampdiff(YEAR, \`db_andrescortes\`.\`users\`.\`birth_date\`, curdate()) AS \`age\`
from
    \`db_andrescortes\`.\`users\`
where
    (timestampdiff(YEAR, \`db_andrescortes\`.\`users\`.\`birth_date\`, curdate()) >= 18);`}
</CodeBlock>