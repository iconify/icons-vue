<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pds0xubfw.css';
import '../../css/m/m-r802bee.css';
import '../../css/c/c6h3u_b7o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pds0xubfw"/><path class="m-r802bee"/><path class="c6h3u_b7o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:medical-thermometer-duo-stroke" /></template>
