createOrReplace

	ref table 'Config bloqueio'

		partition 'Config bloqueio' = m
			mode: import
			source =
					let
					    // Planilha de configuração de bloqueio, na pasta ConfigBloqueio do SharePoint (ao lado de AntiSpoofing e AntiSpam).
					    // Lê só o .xlsx mais recente da pasta (qualquer nome), na aba Rotas. Sem planilha na pasta, ou com a planilha fora do formato,
					    // a tabela fica vazia em vez de dar erro: a atualização do painel continua funcionando e os filtros mostram "Sem configuração".
					    Fonte = SharePoint.Files("https://telefonicacorp.sharepoint.com/sites/Interconexao.TMBNL", [ApiVersion = 15]),
					    Arquivos = Table.SelectRows(Fonte, each Text.Contains(Text.Lower([Folder Path]), "configbloqueio") and Text.Lower([Extension]) = ".xlsx" and not Text.StartsWith([Name], "~") and [Attributes]?[Hidden]? <> true),
					    Vazia = #table(
					        type table [Operadora = text, #"Tipo de rota" = text, Rota = text, IPX = text, #"AS de ITX" = text,
					                    Permite = text, Bloqueia = text, #"Tipo de bloqueio" = text, Regra = text, #"INR2 atual" = text],
					        {}),
					    Ler = (arquivo as binary) as table =>
					        let
					            Pasta = Excel.Workbook(arquivo, null, true),
					            Abas = Table.SelectRows(Pasta, each [Kind] = "Sheet"),
					            // A configuração fica na aba "Rotas". Se a aba mudar de nome, vale a primeira que tiver o cabeçalho "ROTA ENTRADA".
					            TemCabecalhoNaAba = (tabela as table) as logical =>
					                List.AnyTrue(List.Transform(Table.ToRows(Table.FirstN(tabela, 50)), (linha) =>
					                    List.Contains(List.Transform(linha, each try (if _ = null then "" else Text.Upper(Text.Trim(Text.From(_)))) otherwise ""), "ROTA ENTRADA"))),
					            PeloNome = Table.SelectRows(Abas, each Text.Upper(Text.Trim([Name])) = "ROTAS"),
					            Aba = if not Table.IsEmpty(PeloNome) then PeloNome{0}[Data] else Table.SelectRows(Abas, each TemCabecalhoNaAba([Data])){0}[Data],
					            // O cabeçalho é a primeira linha que tem "ROTA ENTRADA"; título e notas acima dele ficam de fora.
					            TemCabecalho = List.Transform(Table.ToRows(Aba), (linha) =>
					                List.Contains(List.Transform(linha, each try (if _ = null then "" else Text.Upper(Text.Trim(Text.From(_)))) otherwise ""), "ROTA ENTRADA")),
					            SemTopo = Table.Skip(Aba, List.PositionOf(TemCabecalho, true)),
					            Cabecalhos = Table.PromoteHeaders(SemTopo, [PromoteAllScalars = true]),
					            NomesLimpos = Table.TransformColumnNames(Cabecalhos, each Text.Upper(Text.Trim(_))),
					            Colunas = Table.SelectColumns(NomesLimpos, {"OPERADORA", "TRAFEGO", "ROTA ENTRADA", "IPX", "AS DE ITX", "PERMITE", "BLOQUEIA", "TIPO BLOQUEIO", "REGRA", "INR2 ATUAL"}),
					            Textos = Table.TransformColumns(Colunas, {}, each try (if _ = null then null else Text.Trim(Text.From(_))) otherwise null),
					            // Linhas de nota e cabeçalho repetido não têm rota.
					            SoRotas = Table.SelectRows(Textos, each [ROTA ENTRADA] <> null and [ROTA ENTRADA] <> "" and Text.Upper([ROTA ENTRADA]) <> "ROTA ENTRADA"),
					            Renomeadas = Table.RenameColumns(SoRotas, {
					                {"OPERADORA", "Operadora"}, {"TRAFEGO", "Tipo de rota"}, {"ROTA ENTRADA", "Rota"}, {"AS DE ITX", "AS de ITX"},
					                {"PERMITE", "Permite"}, {"BLOQUEIA", "Bloqueia"}, {"TIPO BLOQUEIO", "Tipo de bloqueio"}, {"REGRA", "Regra"},
					                {"INR2 ATUAL", "INR2 atual"}})
					        in
					            Table.TransformColumnTypes(Renomeadas, {
					                {"Operadora", type text}, {"Tipo de rota", type text}, {"Rota", type text}, {"IPX", type text}, {"AS de ITX", type text},
					                {"Permite", type text}, {"Bloqueia", type text}, {"Tipo de bloqueio", type text}, {"Regra", type text}, {"INR2 atual", type text}}),
					    Resultado =
					        if Table.IsEmpty(Arquivos) then Vazia
					        else try Ler(Table.First(Table.Sort(Arquivos, {{"Date modified", Order.Descending}}))[Content]) otherwise Vazia
					in
					    Resultado

