<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xcq32qdyy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="xcq32qdyy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:package-open" /></template>
