<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w53uyxf4g.css';
import '../../css/r/ra9o1mz9j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w53uyxf4g"/><path class="ra9o1mz9j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:bulb-on-duo-stroke" /></template>
