<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/skko_acpk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="skko_acpk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:unpkg-logo-filled" /></template>
