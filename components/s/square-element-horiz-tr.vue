<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k8k_lokci.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k8k_lokci"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-element-horiz-tr" /></template>
