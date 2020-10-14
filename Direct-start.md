##If you directly want the finished database script :
```SQL
USE [master]
GO
/****** Object:  Database [Betterave]    Script Date: 07/05/2020 10:58:54 ******/
CREATE DATABASE [Betterave]
 CONTAINMENT = NONE
 ON  PRIMARY 
( NAME = N'Betterave', FILENAME = N'C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER01\MSSQL\DATA\Betterave.mdf' , SIZE = 8192KB , MAXSIZE = UNLIMITED, FILEGROWTH = 65536KB )
 LOG ON 
( NAME = N'Betterave_log', FILENAME = N'C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER01\MSSQL\DATA\Betterave_log.ldf' , SIZE = 73728KB , MAXSIZE = 2048GB , FILEGROWTH = 65536KB )
 WITH CATALOG_COLLATION = DATABASE_DEFAULT
GO
ALTER DATABASE [Betterave] SET COMPATIBILITY_LEVEL = 150
GO
IF (1 = FULLTEXTSERVICEPROPERTY('IsFullTextInstalled'))
begin
EXEC [Betterave].[dbo].[sp_fulltext_database] @action = 'enable'
end
GO
ALTER DATABASE [Betterave] SET ANSI_NULL_DEFAULT OFF 
GO
ALTER DATABASE [Betterave] SET ANSI_NULLS OFF 
GO
ALTER DATABASE [Betterave] SET ANSI_PADDING OFF 
GO
ALTER DATABASE [Betterave] SET ANSI_WARNINGS OFF 
GO
ALTER DATABASE [Betterave] SET ARITHABORT OFF 
GO
ALTER DATABASE [Betterave] SET AUTO_CLOSE OFF 
GO
ALTER DATABASE [Betterave] SET AUTO_SHRINK OFF 
GO
ALTER DATABASE [Betterave] SET AUTO_UPDATE_STATISTICS ON 
GO
ALTER DATABASE [Betterave] SET CURSOR_CLOSE_ON_COMMIT OFF 
GO
ALTER DATABASE [Betterave] SET CURSOR_DEFAULT  GLOBAL 
GO
ALTER DATABASE [Betterave] SET CONCAT_NULL_YIELDS_NULL OFF 
GO
ALTER DATABASE [Betterave] SET NUMERIC_ROUNDABORT OFF 
GO
ALTER DATABASE [Betterave] SET QUOTED_IDENTIFIER OFF 
GO
ALTER DATABASE [Betterave] SET RECURSIVE_TRIGGERS OFF 
GO
ALTER DATABASE [Betterave] SET  DISABLE_BROKER 
GO
ALTER DATABASE [Betterave] SET AUTO_UPDATE_STATISTICS_ASYNC OFF 
GO
ALTER DATABASE [Betterave] SET DATE_CORRELATION_OPTIMIZATION OFF 
GO
ALTER DATABASE [Betterave] SET TRUSTWORTHY OFF 
GO
ALTER DATABASE [Betterave] SET ALLOW_SNAPSHOT_ISOLATION OFF 
GO
ALTER DATABASE [Betterave] SET PARAMETERIZATION SIMPLE 
GO
ALTER DATABASE [Betterave] SET READ_COMMITTED_SNAPSHOT OFF 
GO
ALTER DATABASE [Betterave] SET HONOR_BROKER_PRIORITY OFF 
GO
ALTER DATABASE [Betterave] SET RECOVERY FULL 
GO
ALTER DATABASE [Betterave] SET  MULTI_USER 
GO
ALTER DATABASE [Betterave] SET PAGE_VERIFY CHECKSUM  
GO
ALTER DATABASE [Betterave] SET DB_CHAINING OFF 
GO
ALTER DATABASE [Betterave] SET FILESTREAM( NON_TRANSACTED_ACCESS = OFF ) 
GO
ALTER DATABASE [Betterave] SET TARGET_RECOVERY_TIME = 60 SECONDS 
GO
ALTER DATABASE [Betterave] SET DELAYED_DURABILITY = DISABLED 
GO
EXEC sys.sp_db_vardecimal_storage_format N'Betterave', N'ON'
GO
ALTER DATABASE [Betterave] SET QUERY_STORE = OFF
GO
USE [Betterave]
GO
/****** Object:  UserDefinedFunction [dbo].[CalcSurfaceZone]    Script Date: 07/05/2020 10:58:54 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO

-- =============================================
-- Author:		<Author,,Name>
-- Create date: <Create Date, ,>
-- Description:	<Description, ,>
-- =============================================
CREATE FUNCTION [dbo].[CalcSurfaceZone]
(
	@idZoneConcernee int
)
RETURNS float
AS
BEGIN

	DECLARE @A1 decimal(9,6)
	DECLARE @B1 decimal(9,6)
	DECLARE @C1 decimal(9,6)
	DECLARE @D1 decimal(9,6)
	DECLARE @A2 decimal(9,6)
	DECLARE @B2 decimal(9,6)
	DECLARE @C2 decimal(9,6)
	DECLARE @D2 decimal(9,6)
	DECLARE @v_polygon_string varchar(1000)
	DECLARE @geoArea GEOGRAPHY
	DECLARE @return float

    declare cur cursor static local for
        select zp.lat1, zp.lat2, zp.lat3, zp.lat4, zp.long1, zp.long2, zp.long3, zp.long4 from ZonesPrelevements zp where id = @idZoneConcernee
    open cur

    fetch next from cur into @A1, @B1, @C1, @D1, @A2, @B2, @C2, @D2 

    SET @v_polygon_string = 'POLYGON(('+ convert(varchar(30),@A2) +' '+ convert(varchar(30),@A1) +', '+ convert(varchar(30),@B2) +' '+ convert(varchar(30),@B1) +', '+ convert(varchar(30),@D2) +' '+ convert(varchar(30),@D1) +', '+ convert(varchar(30),@C2) +' '+ convert(varchar(30),@C1) +', '+ convert(varchar(30),@A2) +' '+ convert(varchar(30),@A1) +'))';
    SET @geoArea = Geography::STGeomFromText(@v_polygon_string,4326);
    SET @geoArea = @geoArea.MakeValid();  
    SET @return = (SELECT @geoArea.STArea());

    close cur
    deallocate cur

	RETURN @return

END
GO
/****** Object:  Table [dbo].[ZonesPrelevements]    Script Date: 07/05/2020 10:58:54 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[ZonesPrelevements](
	[id] [int] IDENTITY(1,1) NOT NULL,
	[nom] [nvarchar](45) NOT NULL,
	[lat1] [decimal](9, 6) NOT NULL,
	[lat2] [decimal](9, 6) NOT NULL,
	[lat3] [decimal](9, 6) NOT NULL,
	[lat4] [decimal](9, 6) NOT NULL,
	[long1] [decimal](9, 6) NOT NULL,
	[long2] [decimal](9, 6) NOT NULL,
	[long3] [decimal](9, 6) NOT NULL,
	[long4] [decimal](9, 6) NOT NULL,
	[idEquipeConcernee] [int] NOT NULL,
 CONSTRAINT [PK_ZonesPrelevements] PRIMARY KEY CLUSTERED 
(
	[id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[Prelevements]    Script Date: 07/05/2020 10:58:54 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[Prelevements](
	[id] [int] IDENTITY(1,1) NOT NULL,
	[idEtude] [int] NOT NULL,
	[idPlage] [int] NOT NULL,
	[idZone] [int] NOT NULL,
	[surfacePlage] [float] NOT NULL,
	[estTermine] [bit] NOT NULL,
	[estAbandonne] [bit] NOT NULL,
	[estEnCours] [bit] NOT NULL,
 CONSTRAINT [PK_Etudes_Has_Plages_Has_Zones] PRIMARY KEY CLUSTERED 
(
	[id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  UserDefinedFunction [dbo].[GetBornage]    Script Date: 07/05/2020 10:58:54 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
-- =============================================
-- Author		Author,,Name
-- Create date Create Date,,
-- Description	Description,,
-- =============================================
CREATE FUNCTION [dbo].[GetBornage]
(	
	@idEtude int,
	@idPlage int
)
RETURNS TABLE 
AS
RETURN 
(
	select lat1, long1, lat2, long2, lat3, long3, lat4, long4 from ZonesPrelevements zp
	join Prelevements p on p.idZone=zp.id where p.idEtude=@idEtude and p.idPlage=@idPlage
)
GO
/****** Object:  Table [dbo].[Especes]    Script Date: 07/05/2020 10:58:54 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[Especes](
	[id] [int] IDENTITY(1,1) NOT NULL,
	[nom] [nvarchar](50) NOT NULL,
	[classe] [nvarchar](30) NOT NULL,
	[ordre] [nvarchar](30) NOT NULL,
	[famille] [nvarchar](30) NOT NULL,
	[genre] [nvarchar](30) NOT NULL,
 CONSTRAINT [PK_Especes] PRIMARY KEY CLUSTERED 
(
	[id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[Especes_Has_ZonePrelevements]    Script Date: 07/05/2020 10:58:54 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[Especes_Has_ZonePrelevements](
	[dateRencontre] [date] NOT NULL,
	[idEspece] [int] NOT NULL,
	[idZone] [int] NOT NULL,
	[nbIndividus] [int] NOT NULL
) ON [PRIMARY]
GO
/****** Object:  UserDefinedFunction [dbo].[GetIndividu]    Script Date: 07/05/2020 10:58:54 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO

CREATE FUNCTION [dbo].[GetIndividu]
(    
    @idEtude int,
    @idPlage int
)
RETURNS TABLE 
AS
RETURN 
(
    select esp.nom as especes, esp.classe, esp.ordre, esp.famille, esp.genre, COUNT(esp.nom) as "nombre d'individu", COUNT(esp.nom)/dbo.CalcSurfaceZone(zp.id) as 'Densité individu/m²' from Especes esp
    JOIN Especes_Has_ZonePrelevements ehp on ehp.idEspece=esp.id
    JOIN ZonesPrelevements zp on ehp.idZone=zp.id
    JOIN Prelevements pr on pr.idZone=zp.id
    WHERE pr.estTermine = 1 AND pr.idEtude=@idEtude and pr.idPlage=@idPlage
    GROUP BY esp.nom, esp.classe, esp.ordre, esp.famille, esp.genre, zp.id
)
GO
/****** Object:  UserDefinedFunction [dbo].[GetIndividuParFamille]    Script Date: 07/05/2020 10:58:54 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO


CREATE FUNCTION [dbo].[GetIndividuParFamille]
(    
    @idEtude int,
    @idPlage int
)
RETURNS TABLE 
AS
RETURN 
(
    select esp.classe, esp.ordre, COUNT(esp.famille) as "nombre de famille", COUNT(esp.nom)/dbo.CalcSurfaceZone(zp.id) as 'Densité individu/m²' from Especes esp
    JOIN Especes_Has_ZonePrelevements ehp on ehp.idEspece=esp.id
    JOIN ZonesPrelevements zp on ehp.idZone=zp.id
    JOIN Prelevements pr on pr.idZone=zp.id
    WHERE pr.estTermine = 1 AND pr.idEtude=@idEtude and pr.idPlage=@idPlage
    GROUP BY esp.classe, esp.ordre, esp.famille, zp.id
)
GO
/****** Object:  Table [dbo].[Communes]    Script Date: 07/05/2020 10:58:54 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[Communes](
	[id] [int] IDENTITY(1,1) NOT NULL,
	[nom] [nvarchar](45) NOT NULL,
	[idDepartement] [int] NOT NULL,
 CONSTRAINT [PK_Communes] PRIMARY KEY CLUSTERED 
(
	[id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[Departements]    Script Date: 07/05/2020 10:58:54 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[Departements](
	[id] [int] IDENTITY(1,1) NOT NULL,
	[nom] [nvarchar](45) NOT NULL,
 CONSTRAINT [PK_Departements] PRIMARY KEY CLUSTERED 
(
	[id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[Echantillons]    Script Date: 07/05/2020 10:58:54 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[Echantillons](
	[id] [int] IDENTITY(1,1) NOT NULL,
	[idEspecePresumee] [int] NULL,
	[idEspeceFinale] [int] NULL,
	[estValide] [bit] NOT NULL,
 CONSTRAINT [PK_Echantillons] PRIMARY KEY CLUSTERED 
(
	[id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[Equipes]    Script Date: 07/05/2020 10:58:54 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[Equipes](
	[id] [int] IDENTITY(1,1) NOT NULL,
	[nom] [nvarchar](45) NOT NULL,
 CONSTRAINT [PK_Equipes] PRIMARY KEY CLUSTERED 
(
	[id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[Etudes]    Script Date: 07/05/2020 10:58:54 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[Etudes](
	[id] [int] IDENTITY(1,1) NOT NULL,
	[date] [date] NOT NULL,
	[titre] [nvarchar](45) NOT NULL,
	[idEquipe] [int] NOT NULL,
	[estTerminee] [bit] NOT NULL,
	[estClose] [bit] NOT NULL,
 CONSTRAINT [PK_Etudes] PRIMARY KEY CLUSTERED 
(
	[id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[Plages]    Script Date: 07/05/2020 10:58:54 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[Plages](
	[id] [int] IDENTITY(1,1) NOT NULL,
	[nom] [nvarchar](50) NOT NULL,
	[idCommune] [int] NOT NULL,
	[surface] [float] NULL,
 CONSTRAINT [PK_Plages] PRIMARY KEY CLUSTERED 
(
	[id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[Utilisateurs]    Script Date: 07/05/2020 10:58:54 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[Utilisateurs](
	[id] [int] IDENTITY(1,1) NOT NULL,
	[nom] [varchar](45) NOT NULL,
	[prenom] [varchar](45) NOT NULL,
	[estAdministrateur] [bit] NOT NULL,
	[mdp] [nvarchar](150) NOT NULL,
	[nomUtilisateur] [nvarchar](45) NOT NULL,
	[estDirecteurRecherche] [bit] NOT NULL,
 CONSTRAINT [PK_Utilisateurs] PRIMARY KEY CLUSTERED 
(
	[id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[Utilisateurs_Has_Equipes]    Script Date: 07/05/2020 10:58:54 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[Utilisateurs_Has_Equipes](
	[idUtilisateur] [int] NOT NULL,
	[idEquipe] [int] NOT NULL
) ON [PRIMARY]
GO
ALTER TABLE [dbo].[Communes]  WITH CHECK ADD  CONSTRAINT [FK_Communes_Departements] FOREIGN KEY([idDepartement])
REFERENCES [dbo].[Departements] ([id])
GO
ALTER TABLE [dbo].[Communes] CHECK CONSTRAINT [FK_Communes_Departements]
GO
ALTER TABLE [dbo].[Echantillons]  WITH CHECK ADD  CONSTRAINT [FK_Echantillons_Especes] FOREIGN KEY([idEspecePresumee])
REFERENCES [dbo].[Especes] ([id])
GO
ALTER TABLE [dbo].[Echantillons] CHECK CONSTRAINT [FK_Echantillons_Especes]
GO
ALTER TABLE [dbo].[Echantillons]  WITH CHECK ADD  CONSTRAINT [FK_Echantillons_Especes1] FOREIGN KEY([idEspeceFinale])
REFERENCES [dbo].[Especes] ([id])
GO
ALTER TABLE [dbo].[Echantillons] CHECK CONSTRAINT [FK_Echantillons_Especes1]
GO
ALTER TABLE [dbo].[Especes_Has_ZonePrelevements]  WITH CHECK ADD  CONSTRAINT [FK_Especes_Has_ZonePrelevements_Especes] FOREIGN KEY([idEspece])
REFERENCES [dbo].[Especes] ([id])
GO
ALTER TABLE [dbo].[Especes_Has_ZonePrelevements] CHECK CONSTRAINT [FK_Especes_Has_ZonePrelevements_Especes]
GO
ALTER TABLE [dbo].[Especes_Has_ZonePrelevements]  WITH CHECK ADD  CONSTRAINT [FK_Especes_Has_ZonePrelevements_ZonesPrelevements] FOREIGN KEY([idZone])
REFERENCES [dbo].[ZonesPrelevements] ([id])
GO
ALTER TABLE [dbo].[Especes_Has_ZonePrelevements] CHECK CONSTRAINT [FK_Especes_Has_ZonePrelevements_ZonesPrelevements]
GO
ALTER TABLE [dbo].[Etudes]  WITH CHECK ADD  CONSTRAINT [FK_Etudes_Equipes] FOREIGN KEY([idEquipe])
REFERENCES [dbo].[Equipes] ([id])
GO
ALTER TABLE [dbo].[Etudes] CHECK CONSTRAINT [FK_Etudes_Equipes]
GO
ALTER TABLE [dbo].[Plages]  WITH CHECK ADD  CONSTRAINT [FK_Plages_Communes] FOREIGN KEY([idCommune])
REFERENCES [dbo].[Communes] ([id])
GO
ALTER TABLE [dbo].[Plages] CHECK CONSTRAINT [FK_Plages_Communes]
GO
ALTER TABLE [dbo].[Prelevements]  WITH CHECK ADD  CONSTRAINT [FK_Etudes_Has_Plages_Has_Zones_Etudes] FOREIGN KEY([idEtude])
REFERENCES [dbo].[Etudes] ([id])
GO
ALTER TABLE [dbo].[Prelevements] CHECK CONSTRAINT [FK_Etudes_Has_Plages_Has_Zones_Etudes]
GO
ALTER TABLE [dbo].[Prelevements]  WITH CHECK ADD  CONSTRAINT [FK_Etudes_Has_Plages_Has_Zones_Plages] FOREIGN KEY([idPlage])
REFERENCES [dbo].[Plages] ([id])
GO
ALTER TABLE [dbo].[Prelevements] CHECK CONSTRAINT [FK_Etudes_Has_Plages_Has_Zones_Plages]
GO
ALTER TABLE [dbo].[Prelevements]  WITH CHECK ADD  CONSTRAINT [FK_Etudes_Has_Plages_Has_Zones_ZonesPrelevements] FOREIGN KEY([idZone])
REFERENCES [dbo].[ZonesPrelevements] ([id])
GO
ALTER TABLE [dbo].[Prelevements] CHECK CONSTRAINT [FK_Etudes_Has_Plages_Has_Zones_ZonesPrelevements]
GO
ALTER TABLE [dbo].[Utilisateurs_Has_Equipes]  WITH CHECK ADD  CONSTRAINT [FK_Utilisateurs_Has_Equipes_Equipes] FOREIGN KEY([idEquipe])
REFERENCES [dbo].[Equipes] ([id])
GO
ALTER TABLE [dbo].[Utilisateurs_Has_Equipes] CHECK CONSTRAINT [FK_Utilisateurs_Has_Equipes_Equipes]
GO
ALTER TABLE [dbo].[Utilisateurs_Has_Equipes]  WITH CHECK ADD  CONSTRAINT [FK_Utilisateurs_Has_Equipes_Utilisateurs] FOREIGN KEY([idUtilisateur])
REFERENCES [dbo].[Utilisateurs] ([id])
GO
ALTER TABLE [dbo].[Utilisateurs_Has_Equipes] CHECK CONSTRAINT [FK_Utilisateurs_Has_Equipes_Utilisateurs]
GO
ALTER TABLE [dbo].[ZonesPrelevements]  WITH CHECK ADD  CONSTRAINT [FK_ZonesPrelevements_Equipes] FOREIGN KEY([idEquipeConcernee])
REFERENCES [dbo].[Equipes] ([id])
GO
ALTER TABLE [dbo].[ZonesPrelevements] CHECK CONSTRAINT [FK_ZonesPrelevements_Equipes]
GO
ALTER TABLE [dbo].[Communes]  WITH CHECK ADD  CONSTRAINT [CK_Communes] CHECK  (([id]>(0) AND [id]<=(34968)))
GO
ALTER TABLE [dbo].[Communes] CHECK CONSTRAINT [CK_Communes]
GO
ALTER TABLE [dbo].[Departements]  WITH CHECK ADD  CONSTRAINT [CK_Departements] CHECK  (([id]>(0) AND [id]<=(101)))
GO
ALTER TABLE [dbo].[Departements] CHECK CONSTRAINT [CK_Departements]
GO
ALTER TABLE [dbo].[Prelevements]  WITH CHECK ADD  CONSTRAINT [CK_Prelevements] CHECK  (([estTermine]=(1) AND [estAbandonne]=(0) AND [estEncours]=(0) OR [estTermine]=(0) AND [estAbandonne]=(1) AND [estEncours]=(0) OR [estTermine]=(0) AND [estAbandonne]=(0) AND [estEncours]=(1)))
GO
ALTER TABLE [dbo].[Prelevements] CHECK CONSTRAINT [CK_Prelevements]
GO
ALTER TABLE [dbo].[ZonesPrelevements]  WITH CHECK ADD  CONSTRAINT [CK_ZonesPrelevements] CHECK  (([lat1]<=(90) AND [lat1]>=(-90) AND [lat2]<=(90) AND [lat2]>=(-90) AND [lat3]<=(90) AND [lat3]>=(-90) AND [lat4]<=(90) AND [lat4]>=(-90) AND [long1]<=(180) AND [long1]>=(-180) AND [long2]<=(180) AND [long2]>=(-180) AND [long3]<=(180) AND [long3]>=(-180) AND [long4]<=(180) AND [long4]>=(-180)))
GO
ALTER TABLE [dbo].[ZonesPrelevements] CHECK CONSTRAINT [CK_ZonesPrelevements]
GO
/****** Object:  StoredProcedure [dbo].[SubstitutionEspeces]    Script Date: 07/05/2020 10:58:54 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE PROCEDURE [dbo].[SubstitutionEspeces]
    @idEspece INT,
    @idEspeceARemplacer INT,
    @idZone INT,
    @nombreInserer INT

AS
BEGIN
    SET NOCOUNT ON;
    IF EXISTS(SELECT * FROM Especes_Has_ZonePrelevements
        WHERE idEspece=@idEspeceARemplacer AND idZone=@idZone)
    BEGIN
        DELETE FROM Especes_Has_ZonePrelevements 
        WHERE idEspece = @idEspeceARemplacer
        INSERT INTO Especes_Has_ZonePrelevements (idEspece, idZone, nbIndividus) VALUES (@idEspece, @idZone, @nombreInserer)
    END
    ELSE
    BEGIN
        UPDATE Especes_Has_ZonePrelevements SET nbIndividus = nbIndividus + @nombreInserer FROM Especes_Has_ZonePrelevements
        WHERE idEspece=@idEspece AND idZone=@idZone
    END
END
GO
USE [master]
GO
ALTER DATABASE [Betterave] SET  READ_WRITE 
GO
```
