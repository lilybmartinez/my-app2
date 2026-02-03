<script>
  let records = [];
  let editingId = null;

  let firstName = "";
  let lastName = "";
  let age = "";

  function uid() {
    return crypto.randomUUID();
  }

  function resetForm() {
    firstName = "";
    lastName = "";
    age = "";
    editingId = null;
  }

  function submitForm() {
    if (!firstName || !lastName || !age) return;

    if (editingId) {
      // UPDATE
      records = records.map(r =>
        r.id === editingId ? { ...r, firstName, lastName, age } : r
      );
    } else {
      // CREATE
      records = [
        ...records,
        { id: uid(), firstName, lastName, age }
      ];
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
    records = records.filter(r => r.id !== id);
  }
</script>

<div class="min-h-screen bg-gray-100 p-10">
  <div class="max-w-4xl mx-auto space-y-8">

    <h1 class="text-3xl font-bold">CRUD App (Memory)</h1>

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
          on:click={submitForm}
          class="bg-black text-white px-4 py-2 rounded"
        >
          {editingId ? "Update" : "Add"}
        </button>

        {#if editingId}
          <button
            on:click={resetForm}
            class="border px-4 py-2 rounded"
          >
            Cancel
          </button>
        {/if}
      </div>
    </div>

    <!-- TABLE -->
    <div class="bg-white p-6 rounded-xl shadow">
      <table class="w-full text-left">
        <thead>
          <tr class="border-b font-semibold">
            <th>ID</th>
            <th>First</th>
            <th>Last</th>
            <th>Age</th>
            <th>Actions</th>
          </tr>
        </thead>

        <tbody>
          {#each records as record}
            <tr class="border-b">
              <td class="text-xs">{record.id}</td>
              <td>{record.firstName}</td>
              <td>{record.lastName}</td>
              <td>{record.age}</td>
              <td class="space-x-2">
                <button
                  on:click={() => editRecord(record)}
                  class="bg-blue-500 text-white px-2 py-1 rounded"
                >
                  Edit
                </button>

                <button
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
    </div>

  </div>
</div>
