<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nq5zikbse.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nq5zikbse"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-arrow-in-down-left" /></template>
