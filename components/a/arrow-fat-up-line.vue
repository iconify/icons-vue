<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/urzy8k_qo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="urzy8k_qo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-fat-up-line" /></template>
