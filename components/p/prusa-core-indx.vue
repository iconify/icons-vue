<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mml0goiun.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mml0goiun"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:prusa-core-indx" /></template>
