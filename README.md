body {
  font-family: sans-serif;
  margin: 0;
  padding: 20px;
  background-color: #f4f4f4;
}

.contenedor-tarjetas {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  justify-content: center;
}

.tarjeta {
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 300px;
  background-color: white;
  border-radius: 8px;
  box-shadow: 0 2px 6px rgba(0,0,0,0.1);
  padding: 15px;
  box-sizing: border-box;
}

.tarjeta img {
  width: 100%;
  height: auto;
  border-radius: 4px;
}

.tarjeta h3 {
  margin: 10px 0 5px;
  text-align: center;
}

.tarjeta p {
  text-align: center;
  font-size: 0.95em;
  margin-bottom: 15px;
}

.acciones {
  display: flex;
  justify-content: space-between;
  width: 100%;
}

.etiqueta {
  background-color: #007bff;
  color: white;
  padding: 5px 10px;
  border-radius: 4px;
  font-size: 0.85em;
}

button {
  background-color: #28a745;
  color: white;
  border: none;
  padding: 6px 12px;
  border-radius: 4px;
  cursor: pointer;
}

button:hover {
  background-color: #218838;
}
