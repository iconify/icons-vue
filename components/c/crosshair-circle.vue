<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/ggn3dmzkj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ggn3dmzkj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:crosshair-circle" /></template>
