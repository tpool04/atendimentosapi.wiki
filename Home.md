# Checklist de Funcionalidades Desenvolvidas

## 1. Autenticação de Clientes

	•  Endpoint: POST /api/acessar-conta
	•  Recebe CPF e senha.
	•  Valida credenciais do cliente.
	•  Retorna token JWT em caso de sucesso.
	•  Caso o cliente tenha 2FA ativado, retorna status 202 e orienta a validar o código 2FA.

## 2. Autenticação com 2FA (Two-Factor Authentication)

	•  Endpoint: POST /api/confirmar-2fa
	•  Recebe ID do cliente e código 2FA.
	•  Valida se o cliente possui 2FA ativado e se o código está correto.
	•  Gera e retorna token JWT em caso de sucesso.

## 3. Consulta de Perfil do Cliente

	•  Endpoint: GET /api/perfil/{id}
	•  Requer token JWT no header Authorization.
	•  Valida se o ID do token corresponde ao ID solicitado.
	•  Retorna dados do perfil do cliente autenticado (id, nome, CPF, email, telefone, perfil).

## 4. Tratamento de Erros e Logs

	•  Respostas HTTP apropriadas: 200 (OK), 202 (Accepted), 400 (Bad Request), 401 (Unauthorized), 403 (Forbidden), 404 (Not Found), 500 (Internal Server Error).
	•  Mensagens de erro detalhadas para facilitar o diagnóstico.
	•  Logs informativos e de erro para rastreamento de operações e falhas.

## 5. Boas Práticas e Segurança

	•  Uso de DTOs para respostas e requisições.
	•  Separação de responsabilidades (controllers, services, repositories).
	•  Anotações Swagger para documentação dos endpoints.
	•  Suporte a CORS para integração com frontend.
	•  Geração e validação de tokens JWT.
	•  Hash de senha com MD5 (recomenda-se evoluir para algoritmo mais seguro).
	•  Verificação de autorização em endpoints sensíveis.