<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d3er-d32c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d3er-d32c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide:search-plus" /></template>
