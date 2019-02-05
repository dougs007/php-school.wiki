`CREATE DATABASE  IF NOT EXISTS `phpschool``

`USE `phpschool`;`

`DROP TABLE IF EXISTS `responsavel`;`

`CREATE TABLE `responsavel` (`
``id_responsavel` INT NOT NULL AUTO_INCREMENT,`
``nome` VARCHAR(100) NOT NULL,`
``telefone` VARCHAR(20) DEFAULT NULL,`
``endereco` VARCHAR(100) NOT NULL,`
``data_nascimento` DATE NOT NULL,`
``sexo` CHAR(1) NOT NULL,`
`PRIMARY KEY (`id_responsavel`)`
`) ENGINE=InnoDB DEFAULT CHARSET=utf8;`


`DROP TABLE IF EXISTS `curso`;`

`CREATE TABLE `curso` (`
``id_curso` INT NOT NULL AUTO_INCREMENT,`
``nome` VARCHAR(100) NOT NULL,`
`PRIMARY KEY (`id_curso`),`
`) ENGINE=InnoDB DEFAULT CHARSET=utf8;`
