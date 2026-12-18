<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ye0u2pleo.css';
import '../../css/s/sj_e1kbmy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ye0u2pleo"/><path class="sj_e1kbmy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:framer-duo-stroke" /></template>
