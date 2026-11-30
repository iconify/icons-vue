<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m2yl7cc0e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m2yl7cc0e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:star" /></template>
