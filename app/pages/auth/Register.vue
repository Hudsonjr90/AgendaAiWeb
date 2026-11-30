<template>
  <q-card
    bordered
    class="q-pa-lg border-radius"
    style="width: 520px; max-width: 92vw"
  >
    <q-card-section class="text-center q-pb-md">
      <q-img
        src="/logo.png"
        alt="AgendaAi"
        width="100%"
        fit="contain"
        class="q-mb-md"
      />
      <div class="text-h5 text-weight-bold">Criar conta da empresa</div>
      <div class="text-subtitle2 text-grey-7 q-mt-sm">
        Cadastre sua empresa antes de escolher e pagar o plano.
      </div>
    </q-card-section>

    <q-card-section class="q-pt-none">
      <q-form class="full-width" @submit.prevent="handleRegister">
        <div class="row q-col-gutter-sm">
          <div class="col-12 col-sm-6">
            <q-input
              v-model.trim="firstName"
              outlined
              dense
              label="Nome"
              autocomplete="given-name"
              :disable="loading"
              :rules="[(value) => !!value || 'Informe seu nome.']"
            />
          </div>
          <div class="col-12 col-sm-6">
            <q-input
              v-model.trim="lastName"
              outlined
              dense
              label="Sobrenome"
              autocomplete="family-name"
              :disable="loading"
              :rules="[(value) => !!value || 'Informe seu sobrenome.']"
            />
          </div>
          <div class="col-12">
            <q-input
              v-model="organizationName"
              outlined
              dense
              label="Nome da empresa"
              autocomplete="organization"
              :disable="loading"
              :rules="[
                (value) => !!value || 'Informe o nome da empresa.',
                (value) =>
                  value.trim().length >= 2 ||
                  'Informe ao menos 2 caracteres.',
              ]"
            />
          </div>
          <div class="col-12">
            <q-input
              v-model="organizationSlug"
              outlined
              dense
              label="Identificador da empresa"
              hint="Opcional. Ex.: studio-central"
              :disable="loading"
              :rules="[
                (value) =>
                  !value ||
                  /^[a-z0-9]+(?:-[a-z0-9]+)*$/.test(value) ||
                  'Use letras minúsculas, números e hífens.',
              ]"
            />
          </div>
          <div class="col-12">
            <q-input
              v-model="email"
              outlined
              dense
              label="E-mail"
              type="email"
              autocomplete="email"
              :disable="loading"
              :rules="[
                (value) => !!value || 'Informe seu e-mail.',
                (value) =>
                  /.+@.+\..+/.test(value) || 'Informe um e-mail válido.',
              ]"
            />
          </div>
          <div class="col-12 col-sm-6">
            <q-input
              v-model="phone"
              outlined
              dense
              mask="(##) #####-####"
              label="Telefone"
              type="tel"
              autocomplete="tel"
              :disable="loading"
            />
          </div>
          <div class="col-12 col-sm-6">
            <q-input
              v-model="cpf"
              outlined
              dense
              mask="###.###.###-##"
              label="CPF do responsável"
              autocomplete="off"
              :disable="loading"
            />
          </div>
          <div class="col-12">
            <q-input
              v-model="billingCpfCnpj"
              outlined
              dense
              label="CPF ou CNPJ do pagador"
              hint="Opcional. Se vazio, será usado o CPF do responsável."
              autocomplete="off"
              :disable="loading"
            />
          </div>
          <div class="col-12">
            <q-input
              v-model="password"
              outlined
              dense
              label="Senha"
              :type="showPassword ? 'text' : 'password'"
              autocomplete="new-password"
              :disable="loading"
              :rules="[
                (value) =>
                  value.length >= 8 ||
                  'A senha deve ter pelo menos 8 caracteres.',
              ]"
            >
              <template #append>
                <q-icon
                  :name="showPassword ? 'mdi-eye-off-outline' : 'mdi-eye-outline'"
                  class="cursor-pointer"
                  @click="showPassword = !showPassword"
                />
              </template>
            </q-input>
          </div>
        </div>

        <q-btn
          type="submit"
          color="primary"
          label="Criar conta"
          icon="mdi-account-plus-outline"
          unelevated
          no-caps
          class="full-width q-mt-md"
          :loading="loading"
        />
      </q-form>
    </q-card-section>

    <q-card-section class="text-center q-pt-md">
      <q-btn
        flat
        no-caps
        color="secondary"
        label="Já tem uma conta? Entrar"
        to="/auth/login"
      />
    </q-card-section>
  </q-card>
</template>

<script setup lang="ts">
import { useQuasar } from 'quasar'
import type { LoginResponse, RegisterResponse } from '~/types/api'
import { getErrorMessage } from '~/utils/global'

definePageMeta({
  layout: 'auth',
})

const route = useRoute()
const router = useRouter()
const api = useApi()
const authStore = useAuthStore()
const $q = useQuasar()

const firstName = ref('')
const lastName = ref('')
const organizationName = ref('')
const organizationSlug = ref('')
const email = ref('')
const phone = ref('')
const cpf = ref('')
const billingCpfCnpj = ref('')
const password = ref('')
const showPassword = ref(false)
const loading = ref(false)

async function handleRegister() {
  if (loading.value) return

  loading.value = true
  try {
    await api<RegisterResponse>('/auth/register', {
      method: 'POST',
      body: {
        firstName: firstName.value,
        lastName: lastName.value,
        email: email.value,
        password: password.value,
        organizationName: organizationName.value,
        ...(organizationSlug.value
          ? { organizationSlug: organizationSlug.value }
          : {}),
        ...(phone.value
          ? { phone: phone.value.replace(/\D/g, '') }
          : {}),
        ...(cpf.value
          ? { cpf: cpf.value.replace(/\D/g, '') }
          : {}),
        ...(billingCpfCnpj.value
          ? { billingCpfCnpj: billingCpfCnpj.value }
          : {}),
      },
    })

    const session = await api<LoginResponse>('/auth/login', {
      method: 'POST',
      body: {
        email: email.value,
        password: password.value,
      },
    })
    authStore.setSession(session)

    const plan =
      typeof route.query.plan === 'string' &&
      ['STARTER', 'PRO', 'PREMIUM'].includes(route.query.plan)
        ? route.query.plan
        : undefined
    const billingCycle =
      route.query.billingCycle === 'YEARLY' ||
      route.query.billingCycle === 'MONTHLY'
        ? route.query.billingCycle
        : undefined

    await router.push({
      path: '/admin/billing/checkout',
      query: {
        ...(plan ? { plan } : {}),
        ...(billingCycle ? { billingCycle } : {}),
      },
    })
  } catch (error) {
    $q.notify({
      type: 'negative',
      message: getErrorMessage(
        error,
        'Não foi possível criar a conta. Confira os dados e tente novamente.',
      ),
    })
  } finally {
    loading.value = false
  }
}
</script>
