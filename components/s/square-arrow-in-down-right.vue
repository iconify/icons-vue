<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m28-eabtm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m28-eabtm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-arrow-in-down-right" /></template>
