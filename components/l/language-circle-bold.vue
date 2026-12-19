<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fvq2wmkfu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fvq2wmkfu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:language-circle-bold" /></template>
