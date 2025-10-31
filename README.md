# PARTE-4---Alterando-o-banco-de-dados


USE relíquias_dos_dados;


CREATE TABLE Pacientes (
    id_paciente INT PRIMARY KEY AUTO_INCREMENT,
    nome_paciente VARCHAR(100) NOT NULL,
    data_nascimento DATE NOT NULL
);

CREATE TABLE Medicos (
    id_medico INT PRIMARY KEY AUTO_INCREMENT,
    nome_medico VARCHAR(100) NOT NULL,
    crm VARCHAR(20) UNIQUE NOT NULL,
    especialidade VARCHAR(50)
);

CREATE TABLE Enfermeiros (
    id_enfermeiro INT PRIMARY KEY AUTO_INCREMENT,
    nome_enfermeiro VARCHAR(100) NOT NULL,
    cre VARCHAR(20) UNIQUE NOT NULL
);

CREATE TABLE Quartos (
    id_quarto INT PRIMARY KEY AUTO_INCREMENT,
    numero_quarto VARCHAR(10) NOT NULL,
    tipo_quarto VARCHAR(20) NOT NULL, -- 'apartamento' ou 'enfermaria'
    valor_diaria DECIMAL(10, 2) NOT NULL
);

CREATE TABLE Consultas (
    id_consulta INT PRIMARY KEY AUTO_INCREMENT,
    id_paciente INT NOT NULL,
    id_medico INT NOT NULL,
    data_consulta DATETIME NOT NULL,
    valor_consulta DECIMAL(10, 2) NOT NULL,
    possui_convenio BOOLEAN NOT NULL,
    FOREIGN KEY (id_paciente) REFERENCES Pacientes(id_paciente),
    FOREIGN KEY (id_medico) REFERENCES Medicos(id_medico)
);

CREATE TABLE Receituarios (
    id_receituario INT PRIMARY KEY AUTO_INCREMENT,
    id_consulta INT NOT NULL,
    descricao_medicamentos TEXT NOT NULL,
    FOREIGN KEY (id_consulta) REFERENCES Consultas(id_consulta)
);

CREATE TABLE Internacoes (
    id_internacao INT PRIMARY KEY AUTO_INCREMENT,
    id_paciente INT NOT NULL,
    id_medico_responsavel INT NOT NULL,
    id_quarto INT NOT NULL,
    data_entrada DATETIME NOT NULL,
    data_prevista_alta DATE NOT NULL,
    data_alta_efetiva DATE,
    procedimentos TEXT,
    FOREIGN KEY (id_paciente) REFERENCES Pacientes(id_paciente),
    FOREIGN KEY (id_medico_responsavel) REFERENCES Medicos(id_medico),
    FOREIGN KEY (id_quarto) REFERENCES Quartos(id_quarto)
);

CREATE TABLE Internacao_Enfermeiros (
    id_internacao INT NOT NULL,
    id_enfermeiro INT NOT NULL,
    PRIMARY KEY (id_internacao, id_enfermeiro),
    FOREIGN KEY (id_internacao) REFERENCES Internacoes(id_internacao),
    FOREIGN KEY (id_enfermeiro) REFERENCES Enfermeiros(id_enfermeiro)
);


ALTER TABLE Medicos
ADD COLUMN em_atividade BOOLEAN NOT NULL DEFAULT 1;


UPDATE Medicos
SET em_atividade = 0 
WHERE crm IN ('SP12345', 'RJ54321'); 


