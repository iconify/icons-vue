<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/shyr5wb-r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="shyr5wb-r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:paper-with-justified-text" /></template>
