<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a3axrkb1o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a3axrkb1o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:vite-logo-filled" /></template>
