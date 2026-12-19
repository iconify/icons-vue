<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mw3t2tbzh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mw3t2tbzh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hexagon-nested-link-dot" /></template>
