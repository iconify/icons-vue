<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kow05o-3e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kow05o-3e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:convex-logo-filled" /></template>
