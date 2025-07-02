
<p>This document provides clear instructions for developers using the <strong>Artisan-style WP-CLI commands</strong> in the Radius Booking plugin to quickly scaffold and manage your plugin's modules, database, and API architecture.</p>
<hr>
<h2>📦 Artisan Command Namespace</h2>
<p>All commands are registered under:</p>
<pre><code class="language-bash">wp radius artisan
</code></pre>
<hr>
<h2>⚙️ Module Development Structure</h2>
<p>Each module follows a <strong>standard Laravel-style architecture</strong>:</p>
<pre><code>Model → Repository → Resource → Service → Controller
</code></pre>
<p>You can generate each component manually or in one go using the <code inline="">make:module</code> command.</p>
<hr>
<h2>💪 Available Commands</h2>
<h3>🔧 Table Commands</h3>

Command | Description
-- | --
wp radius artisan make:table TableName | Generate a migration table class (e.g. CategoriesTable).
wp radius artisan delete:table TableName | Delete the migration table class (e.g. CategoriesTable).


<hr>
<h2>🔀 Lifecycle Example</h2>
<p>Let's say you want to create a <code inline="">Location</code> module with migration:</p>
<pre><code class="language-bash">wp radius artisan make:table LocationsTable
wp radius artisan make:module Location
wp radius artisan migrate
</code></pre>
<p>Done! Now you have a fully functional module with:</p>
<ul>
<li>
<p>A <code inline="">Location</code> model</p>
</li>
<li>
<p>API-ready controller</p>
</li>
<li>
<p>Business logic layer</p>
</li>
<li>
<p>REST transformation logic</p>
</li>
<li>
<p>Registered route via your plugin router</p>
</li>
</ul>
<hr>
<h2>🥪 Tips for Developers</h2>
<ul>
<li>
<p>Follow naming conventions (e.g. <code inline="">CategoriesTable</code>, <code inline="">UserProfileRepository</code>).</p>
</li>
<li>
<p>Use <code inline="">make:module</code> when starting fresh to speed up development.</p>
</li>
<li>
<p>Use <code inline="">migrate --refresh</code> frequently during dev to reset schema quickly.</p>
</li>
<li>
<p>Use <code inline="">controller</code>, <code inline="">service</code>, and <code inline="">repository</code> layers to separate responsibilities cleanly.</p>
</li>
<li>
<p>Every generated controller supports RESTful structure and is registered in the plugin API.</p>
</li>
</ul>
<hr>
<h2>📚 Summary Cheat Sheet</h2>
<pre><code class="language-bash"># Table
wp radius artisan make:table CategoriesTable
wp radius artisan delete:table CategoriesTable

# Migration
wp radius artisan migrate
wp radius artisan migrate --refresh
wp radius artisan migrate --status
wp radius artisan migrate --rollback --steps=1

# Module Parts
wp radius artisan make:model User
wp radius artisan make:repository UserRepository
wp radius artisan make:resource UserResource
wp radius artisan make:service UserService
wp radius artisan make:controller UserController

# All-in-One
wp radius artisan make:module User
</code></pre></body></html>