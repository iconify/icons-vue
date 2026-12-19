<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kpc9v3b_s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kpc9v3b_s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-block-align-horiz-left" /></template>
