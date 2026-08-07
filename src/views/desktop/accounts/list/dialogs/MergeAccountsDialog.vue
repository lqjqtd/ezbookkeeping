<template>
    <v-dialog width="720" :persistent="true" v-model="showState">
        <one-column-dialog-layout :disabled="processing"
                                  :title="tt('Merge Accounts into New Group')"
                                  :cancel-button-title="tt('Cancel')"
                                  @cancel="cancel">
            <template #content>
                <div class="mt-2">
                    <div class="text-body-2 text-medium-emphasis mb-2">
                        {{ tt('You have selected {count} accounts', { count: selectedAccounts.length }) }}
                    </div>

                    <div class="selected-accounts-wrapper">
                        <v-list density="compact" lines="two" class="selected-accounts-list">
                            <v-list-item v-for="acct in selectedAccounts" :key="acct.id">
                                <template #prepend>
                                    <v-avatar class="account-icon-bg" size="40"
                                              :color="'#' + (acct.color || 'CCCCCC')">
                                        <ItemIcon class="account-icon" size="1.25rem" icon-type="account" :icon-id="acct.icon" :color="acct.color" />
                                    </v-avatar>
                                </template>
                                <v-list-item-title>{{ acct.name }}
                                    <v-chip size="x-small" class="ms-2" variant="tonal" color="secondary">
                                        {{ acct.type === AccountType.MultiSubAccounts.type ? tt('Multiple Sub-accounts') : tt('Single Account') }}
                                    </v-chip>
                                </v-list-item-title>
                                <v-list-item-subtitle>
                                    {{ categoryName(acct.category) }} · {{ acct.currency }}
                                    <span v-if="acct.type === AccountType.MultiSubAccounts.type && acct.subAccounts" class="ms-1">
                                        ({{ acct.subAccounts.length }} {{ tt('Sub Account') }})
                                    </span>
                                </v-list-item-subtitle>
                            </v-list-item>
                        </v-list>
                    </div>
                </div>

                <v-divider class="my-4" />

                <div class="mt-2">
                    <v-text-field
                        type="text"
                        persistent-placeholder
                        :disabled="processing"
                        :label="tt('New Group Name')"
                        :placeholder="tt('Your account name')"
                        v-model="newGroupName"
                    />
                    <v-row>
                        <v-col cols="12" md="6">
                            <icon-select icon-type="account"
                                         :all-icon-infos="ALL_ACCOUNT_ICONS"
                                         :label="tt('New Group Icon')"
                                         :color="newGroupColor"
                                         :disabled="processing"
                                         v-model="newGroupIcon" />
                        </v-col>
                        <v-col cols="12" md="6">
                            <color-select :all-color-infos="ALL_ACCOUNT_COLORS"
                                          :label="tt('New Group Color')"
                                          :disabled="processing"
                                          v-model="newGroupColor" />
                        </v-col>
                    </v-row>
                </div>

                <div class="mt-4">
                    <div v-if="!categoryConsistent" class="text-error d-flex align-center">
                        <v-icon class="me-2" size="18">mdi-alert-circle-outline</v-icon>
                        {{ tt('All accounts must have the same category') }}
                    </div>
                    <div v-else-if="!currencyConsistent" class="text-warning d-flex align-center">
                        <v-icon class="me-2" size="18">mdi-alert-outline</v-icon>
                        {{ tt('Mixed currencies warning') }}
                    </div>
                    <div v-else class="text-primary d-flex align-center">
                        <v-icon class="me-2" size="18">mdi-information-outline</v-icon>
                        {{ tt('This operation does not affect any transactions') }}
                    </div>
                </div>
            </template>

            <template #footer>
                <v-btn color="secondary" variant="tonal" :disabled="processing" @click="cancel">{{ tt('Cancel') }}</v-btn>
                <v-spacer/>
                <v-btn color="primary" :disabled="processing || !canMerge" @click="confirm">
                    {{ tt('Merge into New Group') }}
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
import { AccountType, AccountCategory } from '@/core/account.ts';

import type { Account } from '@/models/account.ts';
import { ALL_ACCOUNT_ICONS } from '@/consts/icon.ts';
import { ALL_ACCOUNT_COLORS } from '@/consts/color.ts';

type SnackBarType = InstanceType<typeof SnackBar>;

const { tt } = useI18n();
const accountsStore = useAccountsStore();

let resolveFunc: ((result: string) => void) | null = null;
let rejectFunc: ((reason?: unknown) => void) | null = null;

const snackbar = useTemplateRef<SnackBarType>('snackbar');

const showState = ref<boolean>(false);
const processing = ref<boolean>(false);
const selectedAccounts = ref<Account[]>([]);

const newGroupName = ref<string>('');
const newGroupIcon = ref<string>('');
const newGroupColor = ref<string>('000000');

const categoryConsistent = computed<boolean>(() => {
    if (selectedAccounts.value.length < 2) return false;
    const first = selectedAccounts.value[0]?.category;
    if (first === undefined) return false;
    return selectedAccounts.value.every(a => a.category === first);
});

const currencyConsistent = computed<boolean>(() => {
    if (selectedAccounts.value.length < 2) return true;
    const currencies = new Set<string>();
    for (const a of selectedAccounts.value) {
        if (a.type === AccountType.MultiSubAccounts.type && a.subAccounts) {
            for (const s of a.subAccounts) {
                if (s.currency) currencies.add(s.currency);
            }
        } else {
            if (a.currency) currencies.add(a.currency);
        }
    }
    return currencies.size <= 1;
});

const canMerge = computed<boolean>(() => {
    return categoryConsistent.value
        && newGroupName.value.trim().length > 0
        && selectedAccounts.value.length >= 2
        && !processing.value;
});

function categoryName(category: number): string {
    const found = AccountCategory.values().find(c => c.type === category);
    if (found) {
        return tt(found.name);
    }
    return String(category);
}

function open(accounts: Account[]): Promise<string> {
    if (!accounts || accounts.length < 2) {
        return Promise.reject(new Error('at least 2 accounts required'));
    }

    const firstAccount = accounts[0];
    if (!firstAccount) {
        return Promise.reject(new Error('invalid first account'));
    }

    showState.value = true;
    processing.value = false;
    selectedAccounts.value = accounts.slice();

    const second = accounts.length > 1 ? accounts[1] : undefined;
    newGroupName.value = firstAccount.name + (accounts.length > 2 ? ` +${accounts.length - 1}` : (second ? ` & ${second.name}` : ''));
    newGroupIcon.value = firstAccount.icon || '';
    newGroupColor.value = firstAccount.color || '000000';

    return new Promise((resolve, reject) => {
        resolveFunc = resolve;
        rejectFunc = reject;
    });
}

function confirm(): void {
    if (!canMerge.value) return;

    processing.value = true;

    const ids = selectedAccounts.value.map(a => a.id);
    const firstAccount = selectedAccounts.value[0];
    const category = categoryConsistent.value && firstAccount ? firstAccount.category : undefined;

    accountsStore.mergeAccountsToGroup({
        sourceAccountIds: ids,
        newGroupName: newGroupName.value.trim(),
        newGroupIcon: newGroupIcon.value || undefined,
        newGroupColor: newGroupColor.value || undefined,
        category: category
    }).then((newGroupId: string) => {
        processing.value = false;
        snackbar.value?.showMessage(tt('Accounts have been merged'));
        resolveFunc?.(newGroupId);
        showState.value = false;
    }).catch(error => {
        processing.value = false;
        if (!error.processed) {
            snackbar.value?.showError(error?.message ?? tt('Unable to merge accounts'));
        }
    });
}

function cancel(): void {
    if (processing.value) return;
    rejectFunc?.();
    showState.value = false;
}

defineExpose({
    open
});
</script>

<style lang="scss" scoped>
.selected-accounts-wrapper {
    max-height: 200px;
    overflow-y: auto;
    border: 1px solid var(--v-border-color, rgba(0, 0, 0, 0.12));
    border-radius: 8px;
}

.selected-accounts-list {
    padding: 0;
}

.account-icon-bg {
    display: flex;
    align-items: center;
    justify-content: center;
}

.account-icon {
    line-height: 1;
}
</style>
