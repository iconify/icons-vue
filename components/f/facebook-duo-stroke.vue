<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vfj1v-xjn.css';
import '../../css/u/uq3b3jrsg.css';
import '../../css/p/pxs-ddbvh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vfj1v-xjn"/><path class="uq3b3jrsg"/><path class="pxs-ddbvh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:facebook-duo-stroke" /></template>
