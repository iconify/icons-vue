<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/to-54gbbm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="to-54gbbm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-circle-diamond-triangle" /></template>
