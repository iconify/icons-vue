<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n4d6bc64z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n4d6bc64z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:airtable-logo-filled" /></template>
