<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zxnluabzc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zxnluabzc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:monitor-code" /></template>
