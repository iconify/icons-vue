<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kaq-0dvvb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kaq-0dvvb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-corner-arrow-down-right" /></template>
