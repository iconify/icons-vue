<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ipq1z-bjh.css';
import '../../css/l/l__ffqbyv.css';
import '../../css/c/c1hx6wb2h.css';
import '../../css/i/i2wz9nbby.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="l__ffqbyv"/><path class="c1hx6wb2h"/><path class="i2wz9nbby"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:location-add-broken" /></template>
