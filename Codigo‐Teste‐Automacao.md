# Implementação dos Testes Automatizados de API (Node.js)

Para validar as regras de negócio mapeadas na modelagem de Partição de Equivalência, o grupo optou por evoluir os scripts de teste para um software de automação utilizando **Node.js**, **Mocha**, **Chai** e **Supertest**. 

Esta abordagem garante que os testes rodem direto no pipeline de desenvolvimento de forma ágil.

## 💻 Script de Teste Completo (`test/cadastro.test.js`)

```javascript
const request = require('supertest');
const { expect } = require('chai');

const baseUrl = 'http://localhost:8080';

describe('🧪 Testes de API - Endpoint: POST /cadastro', () => {

    it('CT01 — Cadastro com dados válidos (Partição P3)', async () => {
        const payload = {
            email: "usuario@email.com",
            senha: "12345678",
            dataNascimento: "2000-05-10"
        };
        const response = await request(baseUrl).post('/cadastro').send(payload);
        expect(response.status).to.equal(201);
        expect(response.body.status).to.equal('sucesso');
        expect(response.body.mensagem).to.equal('Registrado com sucesso');
    });

    it('CT02 — Erro de Email inválido', async () => {
        const payload = {
            email: "usuarioemail.com",
            senha: "12345678",
            dataNascimento: "2000-05-10"
        };
        const response = await request(baseUrl).post('/cadastro').send(payload);
        expect(response.status).to.equal(400);
        expect(response.body.codigoErro).to.equal('EMAIL_INVALIDO');
    });

    it('CT03 — Erro de Senha inválida', async () => {
        const payload = {
            email: "usuario@email.com",
            senha: "11111111",
            dataNascimento: "2000-05-10"
        };
        const response = await request(baseUrl).post('/cadastro').send(payload);
        expect(response.status).to.equal(400);
        expect(response.body.codigoErro).to.equal('SENHA_INVALIDA');
    });

    it('CT04 — Erro de Data de nascimento inválida (Partição P1)', async () => {
        const payload = {
            email: "usuario@email.com",
            senha: "12345678",
            dataNascimento: "2026-15-40"
        };
        const response = await request(baseUrl).post('/cadastro').send(payload);
        expect(response.status).to.equal(400);
        expect(response.body.codigoErro).to.equal('DATA_INVALIDA');
    });

    it('CT05 — Erro de Idade insuficiente (Partição P2)', async () => {
        const payload = {
            email: "usuario@email.com",
            senha: "12345678",
            dataNascimento: "2012-05-10"
        };
        const response = await request(baseUrl).post('/cadastro').send(payload);
        expect(response.status).to.equal(400);
        expect(response.body.codigoErro).to.equal('IDADE_INSUFICIENTE');
    });
});