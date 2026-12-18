<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x5y3okbyg.css';
import '../../css/q/q9_vrgo9j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x5y3okbyg"/><path class="q9_vrgo9j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:telegram-duo-solid" /></template>
