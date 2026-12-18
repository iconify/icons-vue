<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wk9b92bcd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wk9b92bcd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:badge-plus" /></template>
