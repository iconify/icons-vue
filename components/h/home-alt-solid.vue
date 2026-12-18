<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vx3d2jbwv.css';
import '../../css/h/hld_5ccvz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vx3d2jbwv"/><path class="hld_5ccvz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:home-alt-solid" /></template>
