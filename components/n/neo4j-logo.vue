<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kfb3bd3ay.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kfb3bd3ay"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:neo4j-logo" /></template>
