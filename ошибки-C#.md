пока 
using Syncfusion.Pdf.Parsing;

````c#
Severity	Code	Description	Project	File	Line	Suppression State
Error	CS0246	The type or namespace name 'PdfLoadedDocument' could not be found (are you missing a using directive or an assembly reference?)	Logisto	C:\Users\ira\Source\Repos\Novelco\Novelco\Logisto\Controllers\OrdersController.cs	3574	Active

````
есть шикарный тьюториал

[Creating a Syncfusion MVC Application](https://help.syncfusion.com/aspnetmvc-classic/getting-started)  

[Manually Configure a Basic MVC Razor Application](https://help.syncfusion.com/aspnetmvc-classic/gauge/how-to/manually-configure-a-basic-mvc-razor-application)  

https://help.syncfusion.com/aspnetmvc-classic/gauge/how-to/manually-configure-a-basic-mvc-razor-application

````
Ошибка сервера в приложении '/'.

Не найден сетевой путь 
Описание: Необработанное исключение при выполнении текущего веб-запроса. Изучите трассировку стека для получения дополнительных сведений о данной ошибке и о вызвавшем ее фрагменте кода. 

Сведения об исключении: System.ComponentModel.Win32Exception: Не найден сетевой путь

Ошибка источника: 


Строка 126:				throw new ArgumentNullException("userName");
Строка 127:
Строка 128:			return await UsersDb.IdentityUsers.FirstOrDefaultAsync(x => x.Login == userName);
Строка 129:		}
Строка 130:

Исходный файл: C:\Users\Мишин\Source\Repos\Novelco\Novelco\Logisto\Model\Identity\Stores\UserStore.cs    Строка: 128 

Трассировка стека: 


[Win32Exception (0x80004005): Не найден сетевой путь]

[SqlException (0x80131904): При установлении соединения с SQL Server произошла ошибка, связанная с сетью или с определенным экземпляром. Сервер не найден или недоступен. Убедитесь, что имя экземпляра указано правильно и что на SQL Server разрешены удаленные соединения. (provider: Named Pipes Provider, error: 40 - Не удалось открыть подключение к SQL Server)]
   System.Data.SqlClient.SqlInternalConnectionTds..ctor(DbConnectionPoolIdentity identity, SqlConnectionString connectionOptions, SqlCredential credential, Object providerInfo, String newPassword, SecureString newSecurePassword, Boolean redirectedUserInstance, SqlConnectionString userConnectionOptions, SessionData reconnectSessionData, DbConnectionPool pool, String accessToken, Boolean applyTransientFaultHandling) +821
   System.Data.SqlClient.SqlConnectionFactory.CreateConnection(DbConnectionOptions options, DbConnectionPoolKey poolKey, Object poolGroupProviderInfo, DbConnectionPool pool, DbConnection owningConnection, DbConnectionOptions userOptions) +332
   System.Data.ProviderBase.DbConnectionFactory.CreatePooledConnection(DbConnectionPool pool, DbConnection owningObject, DbConnectionOptions options, DbConnectionPoolKey poolKey, DbConnectionOptions userOptions) +38
   System.Data.ProviderBase.DbConnectionPool.CreateObject(DbConnection owningObject, DbConnectionOptions userOptions, DbConnectionInternal oldConnection) +699
   System.Data.ProviderBase.DbConnectionPool.UserCreateRequest(DbConnection owningObject, DbConnectionOptions userOptions, DbConnectionInternal oldConnection) +89
   System.Data.ProviderBase.DbConnectionPool.TryGetConnection(DbConnection owningObject, UInt32 waitForMultipleObjectsTimeout, Boolean allowCreate, Boolean onlyOneCheckConnection, DbConnectionOptions userOptions, DbConnectionInternal& connection) +426
   System.Data.ProviderBase.DbConnectionPool.TryGetConnection(DbConnection owningObject, TaskCompletionSource`1 retry, DbConnectionOptions userOptions, DbConnectionInternal& connection) +78
   System.Data.ProviderBase.DbConnectionFactory.TryGetConnection(DbConnection owningConnection, TaskCompletionSource`1 retry, DbConnectionOptions userOptions, DbConnectionInternal oldConnection, DbConnectionInternal& connection) +191
   System.Data.ProviderBase.DbConnectionInternal.TryOpenConnectionInternal(DbConnection outerConnection, DbConnectionFactory connectionFactory, TaskCompletionSource`1 retry, DbConnectionOptions userOptions) +154
   System.Data.ProviderBase.DbConnectionClosed.TryOpenConnection(DbConnection outerConnection, DbConnectionFactory connectionFactory, TaskCompletionSource`1 retry, DbConnectionOptions userOptions) +21
   System.Data.SqlClient.SqlConnection.TryOpenInner(TaskCompletionSource`1 retry) +90
   System.Data.SqlClient.SqlConnection.TryOpen(TaskCompletionSource`1 retry) +217
   System.Data.SqlClient.SqlConnection.Open() +96
   LinqToDB.Data.DataConnection.get_Connection() in i:\linq2db\Source\Data\DataConnection.cs:487
   LinqToDB.Data.DataConnection.CreateCommand() in i:\linq2db\Source\Data\DataConnection.cs:556
   LinqToDB.Data.DataConnection.get_Command() in i:\linq2db\Source\Data\DataConnection.cs:550
   LinqToDB.Data.DataConnection.AddParameter(ICollection`1 parms, String name, SqlParameter parm) in i:\linq2db\Source\Data\DataConnection.Linq.cs:142
   LinqToDB.Data.DataConnection.GetParameters(IQueryContext query, PreparedQuery pq) in i:\linq2db\Source\Data\DataConnection.Linq.cs:132
   LinqToDB.Data.DataConnection.LinqToDB.IDataContext.SetQuery(IQueryContext queryContext) in i:\linq2db\Source\Data\DataConnection.Linq.cs:351
   LinqToDB.Linq.Query`1.SetCommand(IDataContext dataContext, Expression expr, Object[] parameters, Int32 idx, Boolean clearQueryHints) in i:\linq2db\Source\Linq\Query.cs:402
   LinqToDB.Linq.<RunQuery>d__11.MoveNext() in i:\linq2db\Source\Linq\Query.cs:369
   LinqToDB.Linq.<Map>d__6a.MoveNext() in i:\linq2db\Source\Linq\Query.cs:1177
   System.Linq.Enumerable.FirstOrDefault(IEnumerable`1 source) +189
   LinqToDB.Linq.Builder.<>c__DisplayClass12`1.<BuildQuery>b__b(QueryContext ctx, IDataContextInfo db, Expression expr, Object[] ps) in i:\linq2db\Source\Linq\Builder\FirstSingleBuilder.cs:97
   LinqToDB.Linq.ExpressionQuery`1.System.Linq.IQueryProvider.Execute(Expression expression) in i:\linq2db\Source\Linq\ExpressionQuery.cs:142
   System.Linq.Queryable.FirstOrDefault(IQueryable`1 source, Expression`1 predicate) +249
   LinqToDB.<>c__DisplayClass5b`1.<FirstOrDefaultAsync>b__5a() in i:\linq2db\Source\AsyncExtensions.cs:429
   System.Threading.Tasks.Task`1.InnerInvoke() +56
   System.Threading.Tasks.Task.Execute() +51
   System.Runtime.CompilerServices.TaskAwaiter.ThrowForNonSuccess(Task task) +92
   System.Runtime.CompilerServices.TaskAwaiter.HandleNonSuccessAndDebuggerNotification(Task task) +58
   System.Runtime.CompilerServices.TaskAwaiter`1.GetResult() +28
   Logisto.Identity.<FindByNameAsync>d__17.MoveNext() in C:\Users\Мишин\Source\Repos\Novelco\Novelco\Logisto\Model\Identity\Stores\UserStore.cs:128
   System.Runtime.CompilerServices.TaskAwaiter.ThrowForNonSuccess(Task task) +92
   System.Runtime.CompilerServices.TaskAwaiter.HandleNonSuccessAndDebuggerNotification(Task task) +58
   System.Runtime.CompilerServices.TaskAwaiter`1.GetResult() +28
   Logisto.Identity.<PasswordSignIn>d__16.MoveNext() in C:\Users\Мишин\Source\Repos\Novelco\Novelco\Logisto\Model\Identity\SignInHelper.cs:135
   System.Runtime.CompilerServices.TaskAwaiter.ThrowForNonSuccess(Task task) +92
   System.Runtime.CompilerServices.TaskAwaiter.HandleNonSuccessAndDebuggerNotification(Task task) +58
   System.Runtime.CompilerServices.TaskAwaiter`1.GetResult() +24
   Logisto.Controllers.<Login>d__9.MoveNext() in C:\Users\Мишин\Source\Repos\Novelco\Novelco\Logisto\Controllers\HomeController.cs:109
   System.Runtime.CompilerServices.TaskAwaiter.ThrowForNonSuccess(Task task) +92
   System.Runtime.CompilerServices.TaskAwaiter.HandleNonSuccessAndDebuggerNotification(Task task) +58
   System.Web.Mvc.Async.TaskAsyncActionDescriptor.EndExecute(IAsyncResult asyncResult) +97
   System.Web.Mvc.Async.<>c__DisplayClass37.<BeginInvokeAsynchronousActionMethod>b__36(IAsyncResult asyncResult) +17
   System.Web.Mvc.Async.WrappedAsyncResult`1.CallEndDelegate(IAsyncResult asyncResult) +10
   System.Web.Mvc.Async.WrappedAsyncResultBase`1.End() +49
   System.Web.Mvc.Async.AsyncControllerActionInvoker.EndInvokeActionMethod(IAsyncResult asyncResult) +32
   System.Web.Mvc.Async.AsyncInvocationWithFilters.<InvokeActionMethodFilterAsynchronouslyRecursive>b__3d() +50
   System.Web.Mvc.Async.<>c__DisplayClass46.<InvokeActionMethodFilterAsynchronouslyRecursive>b__3f() +225
   System.Web.Mvc.Async.<>c__DisplayClass33.<BeginInvokeActionMethodWithFilters>b__32(IAsyncResult asyncResult) +10
   System.Web.Mvc.Async.WrappedAsyncResult`1.CallEndDelegate(IAsyncResult asyncResult) +10
   System.Web.Mvc.Async.WrappedAsyncResultBase`1.End() +49
   System.Web.Mvc.Async.AsyncControllerActionInvoker.EndInvokeActionMethodWithFilters(IAsyncResult asyncResult) +34
   System.Web.Mvc.Async.<>c__DisplayClass2b.<BeginInvokeAction>b__1c() +26
   System.Web.Mvc.Async.<>c__DisplayClass21.<BeginInvokeAction>b__1e(IAsyncResult asyncResult) +100
   System.Web.Mvc.Async.WrappedAsyncResult`1.CallEndDelegate(IAsyncResult asyncResult) +10
   System.Web.Mvc.Async.WrappedAsyncResultBase`1.End() +49
   System.Web.Mvc.Async.AsyncControllerActionInvoker.EndInvokeAction(IAsyncResult asyncResult) +27
   System.Web.Mvc.Controller.<BeginExecuteCore>b__1d(IAsyncResult asyncResult, ExecuteCoreState innerState) +13
   System.Web.Mvc.Async.WrappedAsyncVoid`1.CallEndDelegate(IAsyncResult asyncResult) +29
   System.Web.Mvc.Async.WrappedAsyncResultBase`1.End() +49
   System.Web.Mvc.Controller.EndExecuteCore(IAsyncResult asyncResult) +36
   System.Web.Mvc.Controller.<BeginExecute>b__15(IAsyncResult asyncResult, Controller controller) +12
   System.Web.Mvc.Async.WrappedAsyncVoid`1.CallEndDelegate(IAsyncResult asyncResult) +22
   System.Web.Mvc.Async.WrappedAsyncResultBase`1.End() +49
   System.Web.Mvc.Controller.EndExecute(IAsyncResult asyncResult) +26
   System.Web.Mvc.Controller.System.Web.Mvc.Async.IAsyncController.EndExecute(IAsyncResult asyncResult) +10
   System.Web.Mvc.MvcHandler.<BeginProcessRequest>b__5(IAsyncResult asyncResult, ProcessRequestState innerState) +21
   System.Web.Mvc.Async.WrappedAsyncVoid`1.CallEndDelegate(IAsyncResult asyncResult) +29
   System.Web.Mvc.Async.WrappedAsyncResultBase`1.End() +49
   System.Web.Mvc.MvcHandler.EndProcessRequest(IAsyncResult asyncResult) +28
   System.Web.Mvc.MvcHandler.System.Web.IHttpAsyncHandler.EndProcessRequest(IAsyncResult result) +9
   System.Web.CallHandlerExecutionStep.OnAsyncHandlerCompletion(IAsyncResult ar) +129


Информация о версии: Платформа Microsoft .NET Framework, версия:4.0.30319; ASP.NET, версия:4.6.1637.0 

````