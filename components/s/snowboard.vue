<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fw08cvbcm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fw08cvbcm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:snowboard" /></template>
