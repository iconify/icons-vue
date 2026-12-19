<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lew0lm1iv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lew0lm1iv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:pushpin-off" /></template>
