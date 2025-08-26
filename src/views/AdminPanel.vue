<template>
  <div>
    <h2>Panel de Administrador - CRUD de Posts</h2>

    <form @submit.prevent="createPost" class="crud-form">
      <h3>Crear Nuevo Post</h3>
      <div>
        <label for="title">Título:</label>
        <input type="text" id="title" v-model="newPost.title" required />
      </div>
      <div>
        <label for="content">Contenido:</label>
        <textarea id="content" v-model="newPost.content" required></textarea>
      </div>
      <button type="submit">Crear Post</button>
    </form>

    <ul class="post-list">
      <li v-for="post in posts" :key="post.id" class="post-item">
        <div v-if="editingId === post.id" class="edit-mode">
          <input type="text" v-model="editedPost.title" />
          <textarea v-model="editedPost.content"></textarea>
          <button @click="updatePost">Guardar</button>
          <button @click="cancelEdit">Cancelar</button>
        </div>
        <div v-else class="view-mode">
          <h4>{{ post.title }}</h4>
          <p>{{ post.content }}</p>
          <div class="actions">
            <button @click="editPost(post)">Editar</button>
            <button @click="deletePost(post.id)">Eliminar</button>
          </div>
        </div>
      </li>
    </ul>

  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import axios from 'axios';

const posts = ref([]);
const newPost = ref({ title: '', content: '' });
const editingId = ref(null);
const editedPost = ref({ title: '', content: '' });

const fetchPosts = async () => {
  const token = localStorage.getItem('authToken');
  if (!token) return;

  try {
    const response = await axios.get('http://127.0.0.1:8000/api/posts', {
      headers: {
        Authorization: `Bearer ${token}`,
      },
    });
    posts.value = response.data;
  } catch (err) {
    console.error('Error al obtener los posts:', err);
  }
};

const createPost = async () => {
  const token = localStorage.getItem('authToken');
  try {
    const response = await axios.post('http://127.0.0.1:8000/api/posts', newPost.value, {
      headers: {
        Authorization: `Bearer ${token}`,
      },
    });
    // Agrega el nuevo post a la lista para que se actualice la vista
    posts.value.push(response.data);
    newPost.value = { title: '', content: '' };
  } catch (err) {
    console.error('Error al crear el post:', err);
  }
};

const editPost = (post) => {
  editingId.value = post.id;
  editedPost.value = { ...post };
};

const cancelEdit = () => {
  editingId.value = null;
};

const updatePost = async () => {
  const token = localStorage.getItem('authToken');
  try {
    const response = await axios.put(`http://127.0.0.1:8000/api/posts/${editingId.value}`, editedPost.value, {
      headers: {
        Authorization: `Bearer ${token}`,
      },
    });
    // Encuentra el post y actualiza su contenido
    const index = posts.value.findIndex(p => p.id === editingId.value);
    if (index !== -1) {
      posts.value[index] = response.data;
    }
    editingId.value = null;
  } catch (err) {
    console.error('Error al actualizar el post:', err);
  }
};

const deletePost = async (id) => {
  const token = localStorage.getItem('authToken');
  try {
    await axios.delete(`http://127.0.0.1:8000/api/posts/${id}`, {
      headers: {
        Authorization: `Bearer ${token}`,
      },
    });
    // Filtra el post eliminado para que se actualice la vista
    posts.value = posts.value.filter(post => post.id !== id);
  } catch (err) {
    console.error('Error al eliminar el post:', err);
  }
};

onMounted(fetchPosts);
</script>

<style scoped>
.crud-form {
  margin-bottom: 20px;
  padding: 15px;
  border: 1px solid #ccc;
  border-radius: 8px;
}
.post-list {
  list-style-type: none;
  padding: 0;
}
.post-item {
  border: 1px solid #eee;
  padding: 15px;
  margin-bottom: 10px;
  border-radius: 8px;
}
.actions button {
  margin-right: 10px;
}
.edit-mode input,
.edit-mode textarea {
  width: 100%;
  margin-bottom: 10px;
}
</style>