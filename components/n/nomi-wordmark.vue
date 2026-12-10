<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d4igl70nx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="d4igl70nx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:nomi-wordmark" /></template>
