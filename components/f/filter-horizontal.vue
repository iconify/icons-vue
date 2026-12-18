<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/imcxe4byz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="imcxe4byz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:filter-horizontal" /></template>
