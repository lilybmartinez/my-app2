<script>
  import { onMount } from "svelte";
  import { browser } from "$app/environment";

  const STORAGE_KEY = "crud_records_v1";

  let records = [];
  let editingId = null;

  let firstName = "";
  let lastName = "";
  let age = "";

  function uid() {
    return crypto.randomUUID();
  }

  // Load records when page mounts (browser only)
  onMount(() => {
    if (!browser) return;
    const saved = localStorage.getItem(STORAGE_KEY);
    records = saved ? JSON.parse(saved) : [];
  });

  // Save helper
  function saveRecords(nextRecords) {
    records = nextRecords;
    if (!browser) return;
    localStorage.setItem(STORAGE_KEY, JSON.stringify(records));
  }

  function resetForm() {
    firstName = "";
    lastName = "";
    age = "";
    editingId = null;
  }

  function submitForm() {
    if (!firstName.trim() || !lastName.trim() || age === "") return;

    if (editingId) {
      // UPDATE
      const updated = records.map((r) =>
        r.id === editingId ? { ...r, firstName, lastName, age } : r
      );
      saveRecords(updated);
    } else {
      // CREATE
      const created = [...records, { id: uid(), firstName, lastName, age }];
      saveRecords(created);
    }

    resetForm();
  }

  function editRecord(record) {
    editingId = record.id;
    firstName = record.firstName;
    lastName = record.lastName;
    age = record.age;
  }

  function deleteRecord(id) {
    const filtered = records.filter((r) => r.id !== id);
    saveRecords(filtered);
    if (editingId === id) resetForm();
  }

  function clearAll() {
    saveRecords([]);
    resetForm();
  }
</script>


<div class="min-h-screen bg-gray-100 p-10">
  <div class="max-w-4xl mx-auto space-y-8">
    <h1 class="text-3xl font-bold">CRUD App (Local Storage)</h1>
    <p class="text-gray-600">
      Data persists after refresh via <code class="bg-gray-200 px-1 rounded">localStorage</code>.
    </p>

    <!-- FORM -->
    <div class="bg-white p-6 rounded-xl shadow space-y-4">
      <h2 class="font-semibold text-lg">
        {editingId ? "Update Record" : "Create Record"}
      </h2>

      <div class="grid grid-cols-3 gap-4">
        <input
          class="border p-2 rounded"
          placeholder="First name"
          bind:value={firstName}
        />

        <input
          class="border p-2 rounded"
          placeholder="Last name"
          bind:value={lastName}
        />

        <input
          type="number"
          class="border p-2 rounded"
          placeholder="Age"
          bind:value={age}
        />
      </div>

      <div class="flex gap-2">
        <button
          type="button"
          on:click={submitForm}
          class="bg-black text-white px-4 py-2 rounded"
        >
          {editingId ? "Update" : "Add"}
        </button>

        {#if editingId}
          <button
            type="button"
            on:click={resetForm}
            class="border px-4 py-2 rounded"
          >
            Cancel
          </button>
        {/if}

        <button
          type="button"
          on:click={clearAll}
          class="ml-auto border px-4 py-2 rounded text-red-600"
        >
          Clear All
        </button>
      </div>
    </div>

    <!-- TABLE -->
    <div class="bg-white p-6 rounded-xl shadow">
      <table class="w-full text-left">
        <thead>
          <tr class="border-b font-semibold">
            <th class="py-2">ID</th>
            <th class="py-2">First</th>
            <th class="py-2">Last</th>
            <th class="py-2">Age</th>
            <th class="py-2">Actions</th>
          </tr>
        </thead>

        <tbody>
          {#each records as record}
            <tr class="border-b">
              <td class="text-xs py-2">{record.id}</td>
              <td class="py-2">{record.firstName}</td>
              <td class="py-2">{record.lastName}</td>
              <td class="py-2">{record.age}</td>
              <td class="py-2 space-x-2">
                <button
                  type="button"
                  on:click={() => editRecord(record)}
                  class="bg-blue-500 text-white px-2 py-1 rounded"
                >
                  Edit
                </button>

                <button
                  type="button"
                  on:click={() => deleteRecord(record.id)}
                  class="bg-red-500 text-white px-2 py-1 rounded"
                >
                  Delete
                </button>
              </td>
            </tr>
          {/each}
        </tbody>
      </table>

      {#if records.length === 0}
        <p class="text-gray-500 mt-4">No records yet. Add one above.</p>
      {/if}
    </div>
  </div>
</div>
