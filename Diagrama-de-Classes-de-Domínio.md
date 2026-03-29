<img width="1239" height="785" alt="Diagrama de classes de domínio v2" src="https://github.com/user-attachments/assets/01bd1643-5e44-4665-b494-8a1c827cf9bc" />

**Classes identificadas e seus atributos:**  
**Assinante** — nome, celular, email, cpf  
**Assinatura** — numero, status, dataInicio, protocolo, totalSemanal  
**PlanoAssinatura** — nome, preco, qtdFrutas, qtdLegumes, qtdVerduras  
**Cesta** — semana, total, status, dataCriacao  
**Produto** — nome, tipoProduto (FRUTA/LEGUME/VERDURA), unidade, quantidade, disponivel  
**EnderecoEntrega** — logradouro, numero, complemento, bairro, cidade, cep  
**Pagamento** — valorTotal, status, lastDigCard, dataPagamento, codVerificacao  
**CatalogoSemana** — semana, dataAtualizacao, ativo  

**Associações principais:**  
Assinante realiza Assinatura  
Assinatura seleciona PlanoAssinatura  
Assinatura possui Cesta  
Assinatura usa EnderecoEntrega  
Assinatura gera Pagamento  
PlanoAssinatura possui CatalogoSemana  
Cesta contém Produto  
CatalogoSemana lista Produto