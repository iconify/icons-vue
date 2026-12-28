<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mp6bx3bsp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mp6bx3bsp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:grid-lines-horizontal" /></template>
