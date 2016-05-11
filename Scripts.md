USE [master]
GO
/****** Object:  Database [Edu-Dev]    Script Date: 5/10/2016 3:41:05 PM ******/
CREATE DATABASE [Edu-Dev]
CONTAINMENT = NONE
ON  PRIMARY 
( NAME = N'Edu-Dev', FILENAME = N'C:\Program Files\Microsoft SQL Server\MSSQL12.SQLEXPRESS\MSSQL\DATA\Edu-Dev.mdf' , SIZE = 3264KB , MAXSIZE = UNLIMITED, FILEGROWTH = 1024KB )
LOG ON 
( NAME = N'Edu-Dev_log', FILENAME = N'C:\Program Files\Microsoft SQL Server\MSSQL12.SQLEXPRESS\MSSQL\DATA\Edu-Dev_log.ldf' , SIZE = 832KB , MAXSIZE = 2048GB , FILEGROWTH = 10%)
GO
ALTER DATABASE [Edu-Dev] SET COMPATIBILITY_LEVEL = 120
GO
IF (1 = FULLTEXTSERVICEPROPERTY('IsFullTextInstalled'))
begin
EXEC [Edu-Dev].[dbo].[sp_fulltext_database] @action = 'enable'
end
GO
ALTER DATABASE [Edu-Dev] SET ANSI_NULL_DEFAULT OFF 
GO
ALTER DATABASE [Edu-Dev] SET ANSI_NULLS OFF 
GO
ALTER DATABASE [Edu-Dev] SET ANSI_PADDING OFF 
GO
ALTER DATABASE [Edu-Dev] SET ANSI_WARNINGS OFF 
GO
ALTER DATABASE [Edu-Dev] SET ARITHABORT OFF 
GO
ALTER DATABASE [Edu-Dev] SET AUTO_CLOSE ON 
GO
ALTER DATABASE [Edu-Dev] SET AUTO_SHRINK OFF 
GO
ALTER DATABASE [Edu-Dev] SET AUTO_UPDATE_STATISTICS ON 
GO
ALTER DATABASE [Edu-Dev] SET CURSOR_CLOSE_ON_COMMIT OFF 
GO
ALTER DATABASE [Edu-Dev] SET CURSOR_DEFAULT  GLOBAL 
GO
ALTER DATABASE [Edu-Dev] SET CONCAT_NULL_YIELDS_NULL OFF 
GO
ALTER DATABASE [Edu-Dev] SET NUMERIC_ROUNDABORT OFF 
GO
ALTER DATABASE [Edu-Dev] SET QUOTED_IDENTIFIER OFF 
GO
ALTER DATABASE [Edu-Dev] SET RECURSIVE_TRIGGERS OFF 
GO
ALTER DATABASE [Edu-Dev] SET  ENABLE_BROKER 
GO
ALTER DATABASE [Edu-Dev] SET AUTO_UPDATE_STATISTICS_ASYNC OFF 
GO
ALTER DATABASE [Edu-Dev] SET DATE_CORRELATION_OPTIMIZATION OFF 
GO
ALTER DATABASE [Edu-Dev] SET TRUSTWORTHY OFF 
GO
ALTER DATABASE [Edu-Dev] SET ALLOW_SNAPSHOT_ISOLATION OFF 
GO
ALTER DATABASE [Edu-Dev] SET PARAMETERIZATION SIMPLE 
GO
ALTER DATABASE [Edu-Dev] SET READ_COMMITTED_SNAPSHOT ON 
GO
ALTER DATABASE [Edu-Dev] SET HONOR_BROKER_PRIORITY OFF 
GO
ALTER DATABASE [Edu-Dev] SET RECOVERY SIMPLE 
GO
ALTER DATABASE [Edu-Dev] SET  MULTI_USER 
GO
ALTER DATABASE [Edu-Dev] SET PAGE_VERIFY CHECKSUM  
GO
ALTER DATABASE [Edu-Dev] SET DB_CHAINING OFF 
GO
ALTER DATABASE [Edu-Dev] SET FILESTREAM( NON_TRANSACTED_ACCESS = OFF ) 
GO
ALTER DATABASE [Edu-Dev] SET TARGET_RECOVERY_TIME = 0 SECONDS 
GO
ALTER DATABASE [Edu-Dev] SET DELAYED_DURABILITY = DISABLED 
GO
USE [Edu-Dev]
GO
/****** Object:  Table [dbo].[__EFMigrationsHistory]    Script Date: 5/10/2016 3:41:05 PM ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[__EFMigrationsHistory](
       [MigrationId] [nvarchar](150) NOT NULL,
       [ProductVersion] [nvarchar](32) NOT NULL,
CONSTRAINT [PK_HistoryRow] PRIMARY KEY CLUSTERED 
(
       [MigrationId] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY]

GO
/****** Object:  Table [dbo].[AspNetRoleClaims]    Script Date: 5/10/2016 3:41:05 PM ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[AspNetRoleClaims](
       [Id] [int] IDENTITY(1,1) NOT NULL,
       [ClaimType] [nvarchar](max) NULL,
       [ClaimValue] [nvarchar](max) NULL,
       [RoleId] [nvarchar](450) NOT NULL,
CONSTRAINT [PK_IdentityRoleClaim<string>] PRIMARY KEY CLUSTERED 
(
       [Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]

GO
/****** Object:  Table [dbo].[AspNetRoles]    Script Date: 5/10/2016 3:41:05 PM ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[AspNetRoles](
       [Id] [nvarchar](450) NOT NULL,
       [ConcurrencyStamp] [nvarchar](max) NULL,
       [Name] [nvarchar](256) NULL,
       [NormalizedName] [nvarchar](256) NULL,
CONSTRAINT [PK_IdentityRole] PRIMARY KEY CLUSTERED 
(
       [Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]

GO
/****** Object:  Table [dbo].[AspNetUserClaims]    Script Date: 5/10/2016 3:41:05 PM ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[AspNetUserClaims](
       [Id] [int] IDENTITY(1,1) NOT NULL,
       [ClaimType] [nvarchar](max) NULL,
       [ClaimValue] [nvarchar](max) NULL,
       [UserId] [nvarchar](450) NOT NULL,
CONSTRAINT [PK_IdentityUserClaim<string>] PRIMARY KEY CLUSTERED 
(
       [Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]

GO
/****** Object:  Table [dbo].[AspNetUserLogins]    Script Date: 5/10/2016 3:41:05 PM ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[AspNetUserLogins](
       [LoginProvider] [nvarchar](450) NOT NULL,
       [ProviderKey] [nvarchar](450) NOT NULL,
       [ProviderDisplayName] [nvarchar](max) NULL,
       [UserId] [nvarchar](450) NOT NULL,
CONSTRAINT [PK_IdentityUserLogin<string>] PRIMARY KEY CLUSTERED 
(
       [LoginProvider] ASC,
       [ProviderKey] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]

GO
/****** Object:  Table [dbo].[AspNetUserRoles]    Script Date: 5/10/2016 3:41:05 PM ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[AspNetUserRoles](
       [UserId] [nvarchar](450) NOT NULL,
       [RoleId] [nvarchar](450) NOT NULL,
CONSTRAINT [PK_IdentityUserRole<string>] PRIMARY KEY CLUSTERED 
(
       [UserId] ASC,
       [RoleId] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY]

GO
/****** Object:  Table [dbo].[User]    Script Date: 5/10/2016 3:41:05 PM ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[User](
       [Id] [nvarchar](450) NOT NULL,
       [AccessFailedCount] [int] NOT NULL,
       [ConcurrencyStamp] [nvarchar](max) NULL,
       [Email] [nvarchar](256) NULL,
       [EmailConfirmed] [bit] NOT NULL,
       [FirstName] [nvarchar](max) NULL,
       [IsActive] [bit] NOT NULL,
       [IsSuperAdmin] [bit] NOT NULL,
       [LastModifiedBy] [nvarchar](max) NULL,
       [LastModifiedDate] [datetime2](7) NOT NULL,
       [LockoutEnabled] [bit] NOT NULL,
       [LockoutEnd] [datetimeoffset](7) NULL,
       [NormalizedEmail] [nvarchar](256) NULL,
       [NormalizedUserName] [nvarchar](256) NULL,
       [PasswordHash] [nvarchar](max) NULL,
       [PhoneNumber] [nvarchar](max) NULL,
       [PhoneNumberConfirmed] [bit] NOT NULL,
       [SecurityStamp] [nvarchar](max) NULL,
       [TwoFactorEnabled] [bit] NOT NULL,
       [UserName] [nvarchar](256) NULL,
CONSTRAINT [PK_User] PRIMARY KEY CLUSTERED 
(
       [Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]

GO
INSERT [dbo].[User] ([Id], [AccessFailedCount], [ConcurrencyStamp], [Email], [EmailConfirmed], [FirstName], [IsActive], [IsSuperAdmin], [LastModifiedBy], [LastModifiedDate], [LockoutEnabled], [LockoutEnd], [NormalizedEmail], [NormalizedUserName], [PasswordHash], [PhoneNumber], [PhoneNumberConfirmed], [SecurityStamp], [TwoFactorEnabled], [UserName]) VALUES (N'5c456ac4-668b-44e7-af97-85286e5b2cbe', 0, N'c4be7874-46ee-42f9-9821-a1ca60df9238', N'ronithomas@gmail.com', 0, NULL, 0, 0, NULL, CAST(N'0001-01-01 00:00:00.0000000' AS DateTime2), 1, NULL, N'RONITHOMAS@GMAIL.COM', N'RONITHOMAS@GMAIL.COM', N'AQAAAAEAACcQAAAAEPlewg5mZwhTF6KcNTjImeF+afwD5dQthZPHO7N0zWhI5dXK9BMnhbTZMc921CqiTg==', NULL, 0, N'902e0677-0d6f-493e-8a05-ee69526f80fb', 0, N'ronithomas@gmail.com')
GO
SET ANSI_PADDING ON

GO
/****** Object:  Index [RoleNameIndex]    Script Date: 5/10/2016 3:41:05 PM ******/
CREATE NONCLUSTERED INDEX [RoleNameIndex] ON [dbo].[AspNetRoles]
(
       [NormalizedName] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, SORT_IN_TEMPDB = OFF, DROP_EXISTING = OFF, ONLINE = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
GO
SET ANSI_PADDING ON

GO
/****** Object:  Index [EmailIndex]    Script Date: 5/10/2016 3:41:05 PM ******/
CREATE NONCLUSTERED INDEX [EmailIndex] ON [dbo].[User]
(
       [NormalizedEmail] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, SORT_IN_TEMPDB = OFF, DROP_EXISTING = OFF, ONLINE = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
GO
SET ANSI_PADDING ON

GO
/****** Object:  Index [UserNameIndex]    Script Date: 5/10/2016 3:41:05 PM ******/
CREATE NONCLUSTERED INDEX [UserNameIndex] ON [dbo].[User]
(
       [NormalizedUserName] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, SORT_IN_TEMPDB = OFF, DROP_EXISTING = OFF, ONLINE = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
GO
ALTER TABLE [dbo].[AspNetRoleClaims]  WITH CHECK ADD  CONSTRAINT [FK_IdentityRoleClaim<string>_IdentityRole_RoleId] FOREIGN KEY([RoleId])
REFERENCES [dbo].[AspNetRoles] ([Id])
ON DELETE CASCADE
GO
ALTER TABLE [dbo].[AspNetRoleClaims] CHECK CONSTRAINT [FK_IdentityRoleClaim<string>_IdentityRole_RoleId]
GO
ALTER TABLE [dbo].[AspNetUserClaims]  WITH CHECK ADD  CONSTRAINT [FK_IdentityUserClaim<string>_User_UserId] FOREIGN KEY([UserId])
REFERENCES [dbo].[User] ([Id])
ON DELETE CASCADE
GO
ALTER TABLE [dbo].[AspNetUserClaims] CHECK CONSTRAINT [FK_IdentityUserClaim<string>_User_UserId]
GO
ALTER TABLE [dbo].[AspNetUserLogins]  WITH CHECK ADD  CONSTRAINT [FK_IdentityUserLogin<string>_User_UserId] FOREIGN KEY([UserId])
REFERENCES [dbo].[User] ([Id])
ON DELETE CASCADE
GO
ALTER TABLE [dbo].[AspNetUserLogins] CHECK CONSTRAINT [FK_IdentityUserLogin<string>_User_UserId]
GO
ALTER TABLE [dbo].[AspNetUserRoles]  WITH CHECK ADD  CONSTRAINT [FK_IdentityUserRole<string>_IdentityRole_RoleId] FOREIGN KEY([RoleId])
REFERENCES [dbo].[AspNetRoles] ([Id])
ON DELETE CASCADE
GO
ALTER TABLE [dbo].[AspNetUserRoles] CHECK CONSTRAINT [FK_IdentityUserRole<string>_IdentityRole_RoleId]
GO
ALTER TABLE [dbo].[AspNetUserRoles]  WITH CHECK ADD  CONSTRAINT [FK_IdentityUserRole<string>_User_UserId] FOREIGN KEY([UserId])
REFERENCES [dbo].[User] ([Id])
ON DELETE CASCADE
GO
ALTER TABLE [dbo].[AspNetUserRoles] CHECK CONSTRAINT [FK_IdentityUserRole<string>_User_UserId]
GO
USE [master]
GO
ALTER DATABASE [Edu-Dev] SET  READ_WRITE 
GO
