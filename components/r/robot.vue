<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yzs76mhdq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yzs76mhdq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:robot" /></template>
