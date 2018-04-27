Welcome to the lvs wiki!

Configuração do moodle para o tarefalv antes de instalar o módulo:

Alterar o arquivo moodle/lib/xmldb/xmldb.xsd, linha 13, para <xs:pattern value='[0-9a-z_]{1,30}'/>
Alterar o arquivo moodle/lib/xmldb/xmldb_table.php, linha 47, para const NAME_MAX_LENGTH = 30;  

Referência: https://tracker.moodle.org/browse/MDL-51511