<template>
    <v-dialog width="640" :persistent="true" v-model="showState">
        <one-column-dialog-layout :disabled="processing"
                                  :title="tt('Convert Account Type')"
                                  :cancel-button-title="tt('Cancel')"
                                  @cancel="cancel">
            <template #content>
                <div v-if="isUpgradeToGroup" class="mt-2">
                    <div class="text-body-1 font-weight-medium">
                        {{ tt('Upgrade to Group') }}
                    </div>
                    <div class="mt-2">
                        <v-list-item>
                            <template #prepend>
                                <v-avatar color="grey-lighten-3" class="account-icon" size="48">
                                    <ItemIcon v-if="currentAccount" size="1.5rem" icon-type="account" :icon-id="currentAccount.icon" :color="currentAccount.color" />
                                </v-avatar>
                            </template>
                            <v-list-item-title>{{ currentAccount?.name }}</v-list-item-title>
                            <v-list-item-subtitle>{{ tt('Single Account') }}</v-list-item-subtitle>
                        </v-list-item>
                    </div>
                    <div class="mt-3 text-medium-emphasis">
                        {{ tt('Convert to group with sub-accounts') }}
                    </div>
                    <div class="mt-2 text-primary d-flex align-center">
                        <v-icon class="me-2" size="18">mdi-information-outline</v-icon>
                        {{ tt('This operation does not affect any transactions') }}
                    </div>
                </div>

                <div v-else class="mt-2">
                    <div class="text-body-1 font-weight-medium">
                        {{ tt('Downgrade to Single Account') }}
                    </div>
                    <div class="mt-3 text-medium-emphasis">
                        {{ tt('Convert group with one sub back to single account') }}
                    </div>

                    <div v-if="canDowngrade" class="mt-4">
                        <v-radio-group v-model="keepNameFrom" inline density="comfortable">
                            <v-radio value="parent" :label="tt('Keep name/icon/color from group')" />
                            <v-radio value="sub" :label="tt('Keep name/icon/color from sub-account')" />
                        </v-radio-group>
                    </div>

                    <div v-else class="mt-4 text-error">
                        <v-icon class="me-2" size="18">mdi-alert-circle-outline</v-icon>
                        {{ tt('Only groups with exactly one sub-account can be downgraded') }}
                    </div>

                    <div class="mt-4 text-primary d-flex align-center">
                        <v-icon class="me-2" size="18">mdi-information-outline</v-icon>
                        {{ tt('This operation does not affect any transactions') }}
                    </div>
                </div>
            </template>

            <template #footer>
                <v-btn color="secondary" variant="tonal" :disabled="processing" @click="cancel">{{ tt('Cancel') }}</v-btn>
                <v-spacer/>
                <v-btn color="primary" :disabled="processing || (!isUpgradeToGroup && !canDowngrade)" @click="confirm">
                    {{ tt('Confirm') }}
                    <v-progress-circular indeterminate size="22" class="ms-2" v-if="processing"></v-progress-circular>
                </v-btn>
            </template>
        </one-column-dialog-layout>
    </v-dialog>

    <snack-bar ref="snackbar" />
</template>

<script setup lang="ts">
import SnackBar from '@/components/desktop/SnackBar.vue';

import { computed, ref, useTemplateRef } from 'vue';

import { useI18n } from '@/locales/helpers.ts';
import { useAccountsStore } from '@/stores/account.ts';
import { AccountType } from '@/core/account.ts';

import type { Account } from '@/models/account.ts';

type SnackBarType = InstanceType<typeof SnackBar>;

const { tt } = useI18n();
const accountsStore = useAccountsStore();

let resolveFunc: ((result: boolean) => void) | null = null;
let rejectFunc: ((reason?: unknown) => void) | null = null;

const snackbar = useTemplateRef<SnackBarType>('snackbar');

const showState = ref<boolean>(false);
const processing = ref<boolean>(false);
const currentAccount = ref<Account | undefined>(undefined);
const targetType = ref<number>(AccountType.SingleAccount.type);
const keepNameFrom = ref<'parent' | 'sub'>('parent');

const isUpgradeToGroup = computed<boolean>(() => targetType.value === AccountType.MultiSubAccounts.type);

const canDowngrade = computed<boolean>(() => {
    if (!currentAccount.value) return false;
    if (currentAccount.value.type !== AccountType.MultiSubAccounts.type) return false;
    return Array.isArray(currentAccount.value.subAccounts) && currentAccount.value.subAccounts.length === 1;
});

function open(account: Account, toType: number): Promise<boolean> {
    showState.value = true;
    processing.value = false;
    currentAccount.value = account;
    targetType.value = toType;
    keepNameFrom.value = 'parent';

    return new Promise((resolve, reject) => {
        resolveFunc = resolve;
        rejectFunc = reject;
    });
}

function confirm(): void {
    if (!currentAccount.value || processing.value) return;

    if (!isUpgradeToGroup.value && !canDowngrade.value) {
        return;
    }

    processing.value = true;

    const target = targetType.value;
    const keep = keepNameFrom.value;

    accountsStore.convertAccountType({
        account: currentAccount.value,
        targetType: target,
        keepNameFrom: keep
    }).then(() => {
        processing.value = false;
        snackbar.value?.showMessage(tt('Account type has been converted'));
        resolveFunc?.(true);
        showState.value = false;
    }).catch(error => {
        processing.value = false;
        if (!error.processed) {
            snackbar.value?.showError(error?.message ?? tt('Unable to convert account type'));
        }
    });
}

function cancel(): void {
    if (processing.value) return;
    rejectFunc?.(false);
    showState.value = false;
}

defineExpose({
    open
});
</script>

<style lang="scss" scoped>
.account-icon {
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 24px;
    line-height: 1;
}
</style>
