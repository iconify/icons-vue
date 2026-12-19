<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p5ypo9bgk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p5ypo9bgk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:mic-off" /></template>
