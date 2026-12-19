<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hxflkebbf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hxflkebbf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:list-ordered" /></template>
