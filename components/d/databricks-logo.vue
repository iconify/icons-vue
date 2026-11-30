<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lg2gjkb8f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lg2gjkb8f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:databricks-logo" /></template>
