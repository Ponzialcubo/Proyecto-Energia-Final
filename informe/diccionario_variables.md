# Diccionario de Variables - Dataset energy_spain_final.csv

Este documento describe las columnas presentes en el dataset final utilizado para el análisis.

## Variables Temporales

- **time**: Fecha y hora completa del registro (UTC).
- **date**: Solo la fecha del registro.
- **hour**: La hora del día (0-23).

## Variables de Consumo y Precio

- **consumo_real_MW**: Consumo eléctrico real en megavatios (MW).
- **precio_euro_MWh**: Precio de la electricidad en euros por megavatio-hora (€/MWh).

## Variables de Generación (MW)

- **gen_solar_MW**: Generación de energía solar en MW.
- **gen_eolica_MW**: Generación de energía eólica en MW.
- **gen_nuclear_MW**: Generación de energía nuclear en MW.
- **gen_hidraulica_MW**: Generación de energía hidráulica en MW.
- **gen_gas_MW**: Generación de energía a partir de gas en MW.
- **gen_carbon_MW**: Generación de energía a partir de carbón en MW.
- **gen_biomasa_MW**: Generación de energía a partir de biomasa en MW.
- **gen_residuos_MW**: Generación de energía a partir de residuos en MW.
- **gen_otras_renov_MW**: Generación de energía de otras fuentes renovables en MW.

## Variables de Previsión (MW)

- **prev_solar_dia_sig**: Previsión de generación solar para el día siguiente en MW.
- **prev_eolica_dia_sig**: Previsión de generación eólica para el día siguiente en MW.

## Variables Calculadas

- **gen_renovable_MW**: Suma total de la generación de fuentes renovables en MW.
- **gen_fosil_MW**: Suma total de la generación de fuentes fósiles en MW.
- **generacion_total_MW**: Suma total de toda la generación de energía en MW.
- **porcentaje_renovable**: Porcentaje de la generación total que proviene de fuentes renovables.

## Notas Técnicas

### Fuentes Renovables Incluidas

- Solar fotovoltaica
- Eólica terrestre
- Hidráulica (embalses)
- Biomasa
- Otras renovables

### Fuentes No Renovables Incluidas

- Gas natural
- Carbón
- Nuclear (considerada como fuente de bajas emisiones pero no renovable)

### Calidad de los Datos

- **Valores nulos**: Presentes en algunas variables de generación, tratados mediante interpolación o relleno con ceros según corresponda.
- **Outliers**: Se mantuvieron los valores extremos por ser representativos de situaciones reales del mercado eléctrico.
- **Duplicados**: El dataset fue ampliado mediante duplicación aleatoria para cumplir requisitos del proyecto.

### Unidades de Medida

- **MW (Megavatios)**: Potencia instantánea
- **MWh (Megavatios-hora)**: Energía
- **€/MWh**: Precio de la energía en euros por megavatio-hora
- **%**: Porcentajes sobre el total de generación
