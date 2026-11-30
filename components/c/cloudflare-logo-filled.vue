<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nu73bc02z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nu73bc02z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:cloudflare-logo-filled" /></template>
