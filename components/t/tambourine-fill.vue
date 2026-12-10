<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ov9_b9xmz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="ov9_b9xmz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:tambourine-fill" /></template>
