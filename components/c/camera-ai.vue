<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/emidxgb2g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="emidxgb2g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:camera-ai" /></template>
