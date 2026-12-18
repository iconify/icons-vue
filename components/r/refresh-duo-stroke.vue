<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q2i84qv2i.css';
import '../../css/t/tk1fup_xs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q2i84qv2i"/><path class="tk1fup_xs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:refresh-duo-stroke" /></template>
