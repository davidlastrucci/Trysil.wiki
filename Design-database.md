`CREATE SEQUENCE [dbo].[AnagraficheID] 
  AS [int]
  START WITH 1
  INCREMENT BY 1
GO

CREATE TABLE [dbo].[Anagrafiche](
  [ID] [int] NOT NULL,
  [Nome] [nvarchar](30) NULL,
  [Cognome] [nvarchar](30) NULL,
  [Azienda] [nvarchar](50) NULL,
  [Email] [nvarchar](255) NULL,
  [VersionID] [int] NOT NULL,
  CONSTRAINT [PK_Anagrafiche] PRIMARY KEY CLUSTERED ([ID] ASC) ON [PRIMARY]
) ON [PRIMARY]
GO

ALTER TABLE [dbo].[Anagrafiche] ADD  CONSTRAINT [DF_Anagrafiche_ID]  DEFAULT ((0)) FOR [ID]
ALTER TABLE [dbo].[Anagrafiche] ADD  CONSTRAINT [DF_Anagrafiche_Nome]  DEFAULT (N'') FOR [Nome]
ALTER TABLE [dbo].[Anagrafiche] ADD  CONSTRAINT [DF_Anagrafiche_Cognome]  DEFAULT (N'') FOR [Cognome]
ALTER TABLE [dbo].[Anagrafiche] ADD  CONSTRAINT [DF_Anagrafiche_Azienda]  DEFAULT (N'') FOR [Azienda]
ALTER TABLE [dbo].[Anagrafiche] ADD  CONSTRAINT [DF_Anagrafiche_Email]  DEFAULT (N'') FOR [Email]
ALTER TABLE [dbo].[Anagrafiche] ADD  CONSTRAINT [DF_Anagrafiche_VersionID]  DEFAULT ((0)) FOR [VersionID]
GO`