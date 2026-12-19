<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s9ninl-ec.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s9ninl-ec"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:calculator-bold" /></template>
