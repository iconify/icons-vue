<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mffwkbcaw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mffwkbcaw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:expand-diagonal-flip" /></template>
