<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g2cjzjola.css';
import '../../css/y/yazmefbnv.css';
import '../../css/y/yn0-6obbd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="g2cjzjola"/><path class="yazmefbnv"/><path class="yn0-6obbd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:cm-1x1" /></template>
