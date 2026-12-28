<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mfut7ofmv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mfut7ofmv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:stroke-line-cap-square" /></template>
