<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Product Catalog</title>
  <link
    href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
    rel="stylesheet"
  />
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <nav class="navbar navbar-dark bg-dark">
    <div class="container">
      <a class="navbar-brand" href="#">🛍️ Product Catalog</a>
    </div>
  </nav>

  <div class="container my-4">
    <div class="row mb-3">
      <div class="col-md-3">
        <input
          type="text"
          id="searchInput"
          class="form-control"
          placeholder="Search products..."
        />
      </div>

      <div class="col-md-3">
        <select id="categoryFilter" class="form-select">
          <option value="">All Categories</option>
          <option value="Electronics">Electronics</option>
          <option value="Furniture">Furniture</option>
          <option value="Clothing">Clothing</option>
        </select>
      </div>

      <div class="col-md-3">
        <select id="sortBy" class="form-select">
          <option value="">Sort by</option>
          <option value="price-asc">Price: Low to High</option>
          <option value="price-desc">Price: High to Low</option>
          <option value="rating-desc">Rating: High to Low</option>
        </select>
      </div>

      <div class="col-md-3">
        <button id="filterBtn" class="btn btn-primary w-100">Apply</button>
      </div>
    </div>

    <div id="productContainer" class="row g-4">
      <!-- Products will be loaded here -->
    </div>
  </div>

  <footer class="bg-dark text-center text-light py-3">
    <p class="mb-0">© 2025 Product Catalog | Built with MongoDB, Express & Bootstrap</p>
  </footer>

  <script src="script.js"></script>
</body>
</html>
