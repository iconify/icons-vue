<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mng8e-gnm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mng8e-gnm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:parallelogram" /></template>
