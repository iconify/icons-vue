<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rj14ad0jo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rj14ad0jo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:duckdb-logo" /></template>
