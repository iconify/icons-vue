<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uwryrubyu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uwryrubyu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:switch-square-to-diamond" /></template>
