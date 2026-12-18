<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t1v3txbkn.css';
import '../../css/y/yvamnobmx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t1v3txbkn"/><path class="yvamnobmx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:mic-on-duo-stroke" /></template>
