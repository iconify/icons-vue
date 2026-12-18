<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y90l3ubmy.css';
import '../../css/p/pbuec0bvg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y90l3ubmy"/><path class="pbuec0bvg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:calendar-filled-duo-solid" /></template>
