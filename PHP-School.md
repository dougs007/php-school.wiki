<pre>
CREATE SCHEMA IF NOT EXISTS `escola` DEFAULT CHARACTER SET utf8 ;
USE `escola` ;

-- -----------------------------------------------------
-- Table `escola`.`curso`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `escola`.`curso` (
  `id_curso` INT(11) NOT NULL AUTO_INCREMENT,
  `nome` VARCHAR(100) NULL DEFAULT NULL,
  PRIMARY KEY (`id_curso`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `escola`.`responsavel`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `escola`.`responsavel` (
  `id_responsavel` INT(11) NOT NULL AUTO_INCREMENT,
  `nome` VARCHAR(50) NOT NULL,
  `telefone` VARCHAR(14) NOT NULL,
  `endereco` VARCHAR(200) NOT NULL,
  `data_nascimento` DATE NOT NULL,
  `sexo` CHAR(1) NULL DEFAULT NULL,
  PRIMARY KEY (`id_responsavel`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `escola`.`aluno`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `escola`.`aluno` (
  `id_aluno` INT(11) NOT NULL AUTO_INCREMENT,
  `matricula` VARCHAR(10) NOT NULL,
  `nome` VARCHAR(50) NOT NULL,
  `telefone` VARCHAR(14) NULL DEFAULT NULL,
  `endereco` VARCHAR(200) NULL DEFAULT NULL,
  `data_nascimento` DATE NOT NULL,
  `sexo` CHAR(1) NOT NULL,
  `id_responsavel` INT(11) NULL DEFAULT NULL,
  `id_curso` INT(11) NOT NULL,
  `nota` FLOAT NULL DEFAULT NULL,
  PRIMARY KEY (`id_aluno`),
  INDEX `fk_aluno_responsavel` (`id_responsavel` ASC),
  INDEX `fk_aluno_curso1` (`id_curso` ASC),
  CONSTRAINT `fk_aluno_curso1`
    FOREIGN KEY (`id_curso`)
    REFERENCES `escola`.`curso` (`id_curso`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_aluno_responsavel`
    FOREIGN KEY (`id_responsavel`)
    REFERENCES `escola`.`responsavel` (`id_responsavel`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;

</pre>