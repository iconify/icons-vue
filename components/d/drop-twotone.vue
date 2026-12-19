<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c_kxfx1mu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c_kxfx1mu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:drop-twotone" /></template>
