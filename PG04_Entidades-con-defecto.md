En este apartado se presentan un conjunto de entidades de código con defectos identificadas. 
Para la identificación de defectos se utilizan herramientas específicas (InCode y PMD), herramientas de medición y valores umbrales (SourceMeter y RefactorIT) e inspecciones de código manual.

Por cada instancia del defecto identificada se debe crear una fila con la siguiente información:
C1: Nombre del defecto.
C2: Tipo de la entidad [subsistema|clase|método].
C3: Nombre único (cualificado) de la entidad anómala. Un mismo defecto puede involucrar varias entidades, una fila por cada una. 
C4: Rango de líneas de código donde aparece e hiperenlace al código fuente de la entidad del repositorio público  
C5: Conjunto de métricas e intervalos utilizados para su identificación si existen.
C6: Otras consultas aplicadas para la detección.

### Paquetes con defectos 
|              C1              |   C2    |     C3                            |    C4    |                   C5              |   C6   |
|------------------------------|---------|-----------------------------------|----------|-----------------------------------|--------|
|  Large Class / Data Clumps     | paquete | common.util                       | [util](https://github.com/BroadleafCommerce/BroadleafCommerce/tree/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/util) |  Multiples God Class y Data Clumps| PMD    |
|  Data Class /Feature Envy    | paquete | common.web                        | [web](https://github.com/BroadleafCommerce/BroadleafCommerce/tree/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/web)|  Elevada presencia D.C y F.E      | inCode |
|  Speculative g. / Overengin. | paquete | common.extensibility.context.merge| [merge](https://github.com/BroadleafCommerce/BroadleafCommerce/tree/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/extensibility/context/merge)|  Metodos no usados                | PMD    |
|  Dead code / Abstraction     | paquete | common.resource.service           | [service](https://github.com/BroadleafCommerce/BroadleafCommerce/tree/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/resource/service)|  Clases Dead code                 | PMD    |
|  External Duplication        | paquete | common.copy                       | [copy](https://github.com/BroadleafCommerce/BroadleafCommerce/tree/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/copy)|  Codigo duplicado                 | manual |
|  Complex Hierarchies         | paquete | common.persistence                | [persistence](https://github.com/BroadleafCommerce/BroadleafCommerce/tree/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/persistence)|  violaciones acoplamiento         | PMD    |
                         
### Clases con defectos


**Defectos dentro de clases- Medibles**

|     C1     |   C2    |                C3                 |    C4    |          C5             |    C6    |
|------------|---------|-----------------------------------|----------|-------------------------|----------|
| Large Class  |  clase  | TranslationServiceImpl            | [52-594](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/i18n/service/TranslationServiceImpl.java) | NLOC - NOA - NOM    |  inCode  |
| Large Class  |  clase  | DirectCopyClassTransformer        | [75-1033](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/extensibility/jpa/copy/DirectCopyClassTransformer.java) | NLOC - NOA - NOM  |  inCode  |
| Large Class  |  clase  | SparseTranslationOverrideStrategy | [87-359](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/i18n/service/SparseTranslationOverrideStrategy.java) | NLOC - NOA - NOM  |  inCode  |
| Large Class  |  clase  | TransactionLifecycleMonitor       | [137-545](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/persistence/transaction/TransactionLifecycleMonitor.java) | NLOC - NOA - NOM  |  inCode  |
| Large Class  |  clase  | MultiTenantCopyContext            | [44-388](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/copy/MultiTenantCopyContext.java) | NLOC - NOA - NOM   |  inCode  |
| Large Class  |  clase  | TranslationDaoImpl                | [51-345](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/i18n/dao/TranslationDaoImpl.java) | NLOC - NOA - NOM   |  inCode  |

Nota:(NLOC > 200; NOM > 10; NOA > 5) 

**Defectos dentro de clases- Complejidad innecesaria**

|           C1           |   C2   |                 C3                   |   C4   |     C5        |   C6   |
|------------------------|--------|--------------------------------------|--------|---------------|--------|
| Speculative Generality | Clase  | BroadleafResourceResolverOrder       | [35-51](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/web/resource/resolver/BroadleafResourceResolverOrder.java) | SIX DIT  | PMD |
| Large Class              | Clase  | MergeManager                         | [50-150](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/extensibility/context/merge/MergeManager.java) | NLOC NOM      | PMD    |
| Speculative Generality | Clase  | PaymentGatewayAbstractController     | [20 - 298](common/src/main/java/org/broadleafcommerce/common/web/payment/controller/PaymentGatewayAbstractController.java) | SIX DIT       | PMD |
| Unnecessary Abstration | Clase  | ProductExtensionHander               | [50 - 70](common/src/main/java/org/broadleafcommerce/common/extension/ExtensionHandler.java)30-80  | NLOC NOM      | PMD - manual  |
| Overengineering        | Clase  | AbstractBroadleafwebRequestProcessor | [40-120](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/web/AbstractBroadleafWebRequestProcessor.java) | NLOC NOM      | P;D - manual |
| Speculative Generality | Clase  | AbstractMergeBeanPostProcessor          | [77 - 505](common/src/main/java/org/broadleafcommerce/common/extensibility/context/merge/AbstractMergeBeanPostProcessor.java)  | SIX DIT      | PMD  |


(SIX Elevado; DIT Bajo)

**Defectos dentro de clases -  Duplicación**

|     C1              |     C2    |              C3         |    C4    |          C5             |     C6             |
|---------------------|-----------|-------------------------|----------|-------------------------|--------------------|
|Duplicación externa (Codigo duplicado)  |  Clase    | MergeXmlConfigResource        | [128-153](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/extensibility/context/merge/MergeXmlConfigResource.java)  | NLC |  InCode |
|Duplicación externa (Codigo duplicado)  |  Clase    | MergeManager                  | [350-378](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/extensibility/context/merge/MergeManager.java)  | NLC | InCode |
|Sibling duplication (Codigo duplicado) |  Clase    | doFilterInternalUnlessIgnored | [64-107](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/web/BroadleafThemeResolver.java)  | NLC | InCode   |
|Sibling duplication (Codigo duplicado)|  Clase    | BroadleafRequestFilter        | [71-118](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/web/BroadleafRequestFilter.java) | NLC | InCode |
| Codigo duplicado |   Clase   |EhcacheHydratedCacheJcacheEventListener| [39-71](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/cache/engine/EhcacheHydratedCacheJcacheEventListener.java)       | NLC | PMD |
| Codigo duplicado|   Clase   | BigMemoryHydratedCacheJcacheEventListener| [39-71](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/cache/engine/BigMemoryHydratedCacheJcacheEventListener.java) | NLC | PMD |



**Defectos dentro de clases -  Lógica condicional**

|     C1       |  C2   |     C3      |    C4    |          C5             |     C6             |
|--------------|-------|-------------|----------|-------------------------|--------------------|
| Special Case | Clase |  HydrationScanner  | [96-117](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/cache/engine/HydrationScanner.java#L95) | VG, NLOC. Caso especial en sección default | PMD + Manual |
| Simulated Inheritance | Clase | AbstractMergeBeanPostProcessor | [212-236](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/extensibility/context/merge/AbstractMergeBeanPostProcessor.java) | VG, NLOC, LCOM. Se puede ahorrar el switch aplicando polimorfirmo  | Manual |
| Simulated Inheritance | Clase | SLF4JSupportLoggerAdapter |   [117-132](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/logging/SLF4JSupportLoggerAdapter.java)  | VG, NLOC, LCOM. Se puede ahorrar el switch aplicando polimorfirmo |  Manual |
| Logica condicional demasiado complicada | Clase | TransactionLifecycleMonitor  | [255-288](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/persistence/transaction/TransactionLifecycleMonitor.java) | VG, NLOC. Hay un switch exhaustivo con un campo default | PMD |
| Simulated Inheritance | Clase | SystemSupportLoggerAdapter | [180-201](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/logging/SystemSupportLoggerAdapter.java) | VG, NLOC, LCOM. Se puede ahorrar el switch aplicando polimorfirmo | Manual |
| Null check | Clase | FileSystemResponseWrapper | [55](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/web/util/FileSystemResponseWrapper.java)  | Comprobación de estado null| PMD + Manual |


**Defectos entre clases - Datos**

|     C1     |   C2    |             C3               |    C4    |                         C5                                                 |   C6  |
|------------|---------|------------------------------|----------|----------------------------------------------------------------------------|-------|
|Data class  | Clase   |BroadleafResourceResolverOrder|   [35-51](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/web/resource/resolver/BroadleafResourceResolverOrder.java#L35-L51)  |LCOM, NOA, WMC. Encapsulation (many public attributes -> NOA alto), Cohesion (weak -> LCOM alto). | InCode|
|Data class  | Clase   | EmailInfo | [31-160](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/email/service/info/EmailInfo.java#L31-L160)|  LCOM, NOA, WMC. Expone datos via accesores; impacta Cohesion (-> LCOM alto).|  InCode.      |
|Data Class  | Clase   |   PageDTO                    |  [12-151](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/page/dto/PageDTO.java#L12-L151)   |  LCOM, NOA, WMC. Expone datos via accesores; impacta Cohesion (-> LCOM alto). | Incode     |
|Data Class  |   Clase |  EmailTrackingClicksImpl     | [43-205](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/email/domain/EmailTrackingClicksImpl.java#L43-L205)         |   LCOM, NOA, WMC.Expone datos via accesores; impacta Cohesion (-> LCOM alto). (Entidad JPA).                                                                         |  InCode     |
| Data Class      |Clase   | XFormParams  |  [990-1032](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/extensibility/jpa/copy/DirectCopyClassTransformer.java#L990-L1032)     | LCOM, NOA, WMC. Expone datos via accesores (Inner class data holder). |  InCode     |
|   Data Class   | Clase   |   Filter                   |[30-88](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/filter/Filter.java#L30-L88)          |LCOM, NOA, WMC. Expone datos config via accesores (Bean de config). |  InCode     |


**Defectos entre clases – Herencia**

|              C1                  |  C2   |              C3              |    C4   |                C5               |    C6   |
|----------------------------------|-------|------------------------------|---------|---------------------------------|---------|
|Legado rechazado (Refused Bequest)| Clase | PropertyConfigurer           | [31-33](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/extensibility/config/PropertyConfigurer.java) | DIT>1, SIX, NOM. Los métodos con override no cambian nada de los originales. | PMD |
| Lazy Class (Abstract Class Without Any methods) | Clase | AbstractSupportLoggerAdapter | [23-41](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/logging/AbstractSupportLoggerAdapter.java) | NOM, WMC, NOA, NLOC. Esta clase abstracta no tiene métodos, podría ser una clase concreta | PMD |
| Lazy Class (Abstract Class Without Any methods) | Clase | OptionalEnterpriseSiteMapConfiguration _SiteMapGeneratorConfigurationTemplate| [42-51](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/sitemap/domain/weave/OptionalEnterpriseSiteMapConfigurationSiteMapGeneratorConfigurationTemplate.java) | NOM, WMC, NOA, NLOC. Esta clase abstracta no tiene métodos, podría ser una clase concreta | PMD |
| Intimidad inapropiada (Inappropriate Intimacy) | Clase | MultiTenantCopier | [248-249](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/copy/MultiTenantCopier.java) | LCOM, CBO, LoD (Law of Demeter). Accede directamente a métodos internos de otros objetos | PMD |
| Lazy Class | Clase | Holder | [389-400](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/util/StreamingTransactionCapableUtil.java) | NOM, WMC, NOA, NLOC. No tiene suficiente funcionalidad | PMD + manual |
| Lazy Class | Clase | TransactionContainer | [243-266](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/util/tenant/IdentityExecutionUtils.java) | NOM, WMC, NOA, NLOC. No tiene suficiente funcionalidad | PMD + manual |


**Defectos entre clases – Responsabilidad**

|     C1     |     C2    |     C3                               |    C4    |          C5             |     C6             |
|------------|-----------|--------------------------------------|----------|-------------------------|--------------------|
|Feature Envy| Método    | getHydrationDescriptor               | [40-62](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/cache/engine/AbstractHydratedCacheManager.java)           | inCode - Feature Envy | inCode  |
|Feature Envy| Método    | populateFromCache                    | [84-121](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/cache/HydratedSetup.java)                                | inCode - Feature Envy | inCode  |
|Feature Envy| Método    | runOperationByIdentifier             | [44-99](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/util/tenant/IdentityExecutionUtils.java)                  | inCode - Feature Envy | inCode  |
| Middle Man | Método    | countTranslationEntries              | [172-198](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/i18n/dao/TranslationDaoImpl.java)                       | Law of Demeter        | PMD     |
| Middle Man | Método    | readAllSystemProperties              | [87-110](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/config/dao/SystemPropertiesDaoImpl.java)                 | Law of Demeter        | PMD     |
| Middle Man | Método    | reviewDirectCopyTransformAnnotations | [402-490](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/extensibility/jpa/copy/DirectCopyClassTransformer.java) | Law of Demeter        | PMD     |


**Defectos entre clases- Adecuación al cambio**

|     C1                 |     C2   |     C3                    |    C4    |          C5             |     C6             |
|------------------------|----------|---------------------------|----------|-------------------------|--------------------|
|Change Divergent        | Clase    |DirectCopyClassTransformer |[DirectCopyClassTransformer](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/extensibility/jpa/copy/DirectCopyClassTransformer.java) | CBO(>20: 40), WMC, Excessive Imports, God Class                   | PMD |
|Change Divergent        | Clase    |TranslationDaoImpl         |[TranslationDaoImpl](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/i18n/dao/TranslationDaoImpl.java)                               | CBO(>20: 22), God Class, Too Many Methods                         | PMD |
|Change Divergent        | Clase    |BroadleafRequestContext    |[BroadleafRequestContext](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/web/BroadleafRequestContext.java)                          | CBO(>20: 27), WMC, Excessive Imports, God Class, Too Many Methods | PMD |
|Shotgun Surgery         | Clase    |IdentityUtilContext        |[IdentityUtilContext](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/util/tenant/IdentityUtilContext.java)                          | Loose Coupling                                                    | PMD |
|Shotgun Surgery         | Clase    |BLCArrayUtils              |[BLCArrayUtils](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/util/BLCArrayUtils.java)                                             | Loose Coupling                                                    | PMD |
|Shotgun Surgery         | Clase    |TransactionInfo            |[TransactionInfo](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/persistence/transaction/TransactionInfo.java)                      | Loose Coupling                                                    | PMD |


**Defectos entre clases- Biblioteca de clases**

|     C1                  |     C2   |     C3      |    C4    |          C5             |     C6             |
|-------------------------|----------|-------------|----------|-------------------------|--------------------|
|Incomplete Library Class | Clase    |BroadleafThemeResolverFilter |[BroadleafThemeResolverFilter](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/web/BroadleafThemeResolverFilter.java) |Sibling Duplication |Manual + inCode |
|Incomplete Library Class | Clase    |BroadleafRequestFilter |[BroadleafRequestFilter](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/common/src/main/java/org/broadleafcommerce/common/web/BroadleafRequestFilter.java)                   |Sibling Duplication |Manual + inCode |
|                         |          |             |          |                         |                    |
|                         |          |             |          |                         |                    |
|                         |          |             |          |                         |                    |
|                         |          |             |          |                         |                    |


### Métodos con defectos


|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Data Clumps| Método    |  buildPredicate | [96-98](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/admin/broadleaf-admin-module/src/main/java/org/broadleafcommerce/admin/server/service/handler/ISOCountryPersistenceHandler.java#L106-L115)         |    Long Parameter List                     |  InCode                |
|Data Clumps| Método     | TargetItemRulesValidator#validate  |  [40-54](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/admin/broadleaf-admin-module/src/main/java/org/broadleafcommerce/admin/server/service/persistence/validation/TargetItemRulesValidator.java#L40-L54)   |  Long Parameter List /Similar firm in other methdos               |  InCode                |
|     Data Clumps       |   Método        |   saveEntity          |   [113-117](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/admin/broadleaf-contentmanagement-module/src/main/java/org/broadleafcommerce/cms/admin/web/controller/AdminPageController.java#L113-L117)      | Long Parameter List                        |     InCode               |
|   Duplication         | Método          |   equals          |  [155-176](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/admin/broadleaf-contentmanagement-module/src/main/java/org/broadleafcommerce/cms/structure/domain/StructuredContentImpl.java#L155-L176)        |External Duplication                          |  InCode                  |
|   Duplication        |   Método        |   addMetadataFromFieldType          |  [211-568](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/admin/broadleaf-open-admin-platform/src/main/java/org/broadleafcommerce/openadmin/server/dao/provider/metadata/DefaultFieldMetadataProvider.java#L211)        |        Internal Duplication                |    InCode                |
|      Feature Envy      |  Método         |   fetch          |  [1098-1143](https://github.com/BroadleafCommerce/BroadleafCommerce/blob/develop-7.0.x/admin/broadleaf-open-admin-platform/src/main/java/org/broadleafcommerce/openadmin/server/service/AdminEntityServiceImpl.java#L1098-L1143)        |Uso intensivo de clases externas, débil conexión a clase contenedora.                         |   InCode                 |

