<script setup lang="ts">
definePageMeta({
  layout: "auth",
  requiresAuth: true,
  middleware: ["role"],
  roles: ["admin", "ceo"]
})

import { z } from "zod"
import { reactive, ref, onMounted, watch, computed } from "vue"
import ComponentCard from "@/components/common/ComponentCard.vue"
import PermissionTable from "@/components/forms/PermissionTable.vue"

const { errorMsg, successMsg } = useMessage()
const route = useRoute()
const roleId = route.params.id

const loading = ref(false)
const isReady = ref(false)

errorMsg.value = null
successMsg.value = null

type Permission = { id: number; name: string; slug: string }

type RolePermission = {
  id: number
  name: string
  slug: string
  permissions: Permission[]
}

type FormDataAPIResponse = {
  roles: Record<string, string>
  role_permissions: RolePermission[]
}

type RoleDetailAPIResponse = {
  message: string
  data: RolePermission
}

// =============================
// STATE
// =============================
const form = reactive({
  name: "",
  slug: "",
  permissions: {} as Record<string, number>,
})

const rolePermissionsData = ref<RolePermission[]>([])
const roleData = ref<RolePermission | null>(null)

// Deduplicated list of all available permissions for PermissionTable
const allPermissions = computed<Permission[]>(() => {
  const map = new Map<string, Permission>()
  rolePermissionsData.value.forEach(role => {
    role.permissions.forEach(p => {
      if (!map.has(p.slug)) map.set(p.slug, p)
    })
  })
  return Array.from(map.values())
})

// =============================
// INIT ALL PERMISSIONS (BASE)
// =============================
const initializePermissions = () => {
  const all: Record<string, number> = {}
  allPermissions.value.forEach(p => {
    all[p.slug] = 0
  })
  form.permissions = all
}

// =============================
// LOAD ALL AVAILABLE PERMISSIONS
// =============================
const fetchFormData = async () => {
  try {
    // Replace URL if you created a separate route like /admin-secure/role-permissions-form-data
    const res = await $fetch<FormDataAPIResponse>(
      "/admin-secure/user-permissions-form-data-all"
    )
    rolePermissionsData.value = res.role_permissions || []
    initializePermissions()
  } catch (err: any) {
    errorMsg.value = err?.data?.message || "Failed to load permissions list"
  }
}

// =============================
// LOAD ROLE DETAIL (show)
// =============================
const loadRole = async () => {
  try {
    loading.value = true
    const res = await $fetch<RoleDetailAPIResponse>(
      `/admin-secure/role-permissions/${roleId}`
    )
    roleData.value = res?.data ?? null
  } catch (err: any) {
    errorMsg.value = err?.data?.message || "Failed to load role data"
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  fetchFormData()
  loadRole()
})

// =============================
// APPLY ROLE PERMISSIONS
// =============================
watch(
  [roleData, rolePermissionsData],
  ([r]) => {
    if (!r || !rolePermissionsData.value.length) return

    initializePermissions()

    form.name = r.name ?? ""
    form.slug = r.slug ?? ""

    // Check permissions belonging to this role
    r.permissions?.forEach(p => {
      form.permissions[p.slug] = 1
    })

    isReady.value = true
  },
  { immediate: true }
)

// =============================
// VALIDATION
// =============================
const errors = reactive<Record<string, string>>({})
const schema = z.object({
  name: z.string().min(1, "Role name is required"),
  slug: z.string().min(1, "Role slug is required"),
  permissions: z.record(z.string(), z.number()).optional(),
})

const validateField = (field: keyof typeof schema.shape) => {
  try {
    const part = schema.pick({ [field]: true } as any)
    part.parse({ [field]: form[field as keyof typeof form] })
    errors[field as string] = ""
  } catch (err: any) {
    errors[field as string] = err.errors?.[0]?.message || ""
  }
}

watch(() => form.name, () => validateField("name"))
watch(() => form.slug, () => validateField("slug"))

// =============================
// SUBMIT (UPDATE)
// =============================
const submitForm = async () => {
  loading.value = true
  errorMsg.value = null
  successMsg.value = null

  Object.keys(errors).forEach(k => (errors[k] = ""))

  const parsed = schema.safeParse(form)

  if (!parsed.success) {
    parsed.error.errors.forEach(e => {
      errors[e.path[0] as string] = e.message
    })
    loading.value = false
    return
  }

  try {
    const payload = {
      name: form.name,
      slug: form.slug,
      permissions: form.permissions,
    }

    await $fetch(`/admin-secure/role-permissions/${roleId}`, {
      method: "PUT",
      body: payload,
    })

    successMsg.value = "Data updated successfully!"
  } catch (err: any) {
    errorMsg.value = err?.data?.message || "Error while saving"
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <div class="max-w-4xl mx-auto p-4">

    <!-- Messages -->
    <div v-if="errorMsg" class="mb-3 p-2 rounded bg-red-500/20 text-red-300 text-sm">
      {{ errorMsg }}
    </div>
    <div v-if="successMsg" class="mb-3 p-2 rounded bg-emerald-500/20 text-emerald-300 text-sm">
      {{ successMsg }}
    </div>

    <!-- Role Info -->
    <ComponentCard title="Role Information">
      <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
        <div>
          <label class="block text-sm mb-1">Role Name</label>
          <input v-model="form.name" type="text" class="input" placeholder="Role name" readonly/>
          <p v-if="errors.name" class="error">{{ errors.name }}</p>
        </div>

        <div>
          <label class="block text-sm mb-1">Role Slug</label>
          <input v-model="form.slug" type="text" class="input" placeholder="role-slug" readonly/>
          <p v-if="errors.slug" class="error">{{ errors.slug }}</p>
        </div>
      </div>
    </ComponentCard>

    <!-- Permissions -->
    <ComponentCard title="Permissions" class="mt-6">
      <PermissionTable
        v-model="form.permissions"
        :data="allPermissions"
      />
    </ComponentCard>

    <div class="mt-6 text-right">
      <button
        @click="submitForm"
        :disabled="loading"
        class="px-6 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 disabled:opacity-50"
      >
        {{ loading ? "Saving..." : "Update" }}
      </button>
    </div>

  </div>
</template>

<style scoped>
.input {
  width: 100%;
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 8px;
}
.error {
  font-size: 12px;
  color: red;
}
</style>