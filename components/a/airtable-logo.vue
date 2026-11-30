<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zi45n45ws.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zi45n45ws"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:airtable-logo" /></template>
