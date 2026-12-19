<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zv8hd9vgf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zv8hd9vgf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:bandaids-2" /></template>
