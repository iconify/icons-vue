<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qh2zg31xj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qh2zg31xj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-circle-cross-line" /></template>
