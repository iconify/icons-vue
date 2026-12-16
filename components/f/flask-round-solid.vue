<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d3h2x0eps.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d3h2x0eps"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:flask-round-solid" /></template>
