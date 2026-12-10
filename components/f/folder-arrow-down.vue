<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p25_h_58s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="p25_h_58s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:folder-arrow-down" /></template>
