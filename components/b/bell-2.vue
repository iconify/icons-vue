<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/td940kbxh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="td940kbxh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:bell-2" /></template>
