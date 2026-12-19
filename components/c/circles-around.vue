<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ubb5m2rmj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ubb5m2rmj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circles-around" /></template>
