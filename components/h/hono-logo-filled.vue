<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/ws3tp147v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ws3tp147v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:hono-logo-filled" /></template>
