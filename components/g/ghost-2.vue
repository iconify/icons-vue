<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yyvj_zbqj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yyvj_zbqj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:ghost-2" /></template>
