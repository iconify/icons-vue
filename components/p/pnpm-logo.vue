<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cwusa2rfn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cwusa2rfn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:pnpm-logo" /></template>
