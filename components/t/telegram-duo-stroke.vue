<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g61__n7ju.css';
import '../../css/x/xr_6pdz5x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g61__n7ju"/><path class="xr_6pdz5x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:telegram-duo-stroke" /></template>
