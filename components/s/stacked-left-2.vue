<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jg5r9urjy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jg5r9urjy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:stacked-left-2" /></template>
