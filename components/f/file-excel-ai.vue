<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nakln6b4t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nakln6b4t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-excel-ai" /></template>
