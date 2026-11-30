<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g_dlk8d9g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g_dlk8d9g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:truenas-logo-filled" /></template>
