<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nvsn3nb4y.css';
import '../../css/h/hxt03ebmo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nvsn3nb4y"/><path class="hxt03ebmo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:notion-duo-stroke" /></template>
