<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hfq-fde4m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="hfq-fde4m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:pygame-wordmark" /></template>
