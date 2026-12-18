<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/ppag8p7bm.css';
import '../../css/y/yg5l9nbgi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ppag8p7bm"/><path class="yg5l9nbgi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:link-chain-horizontal-duo-stroke" /></template>
