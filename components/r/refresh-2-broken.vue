<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qh7tysboq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qh7tysboq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:refresh-2-broken" /></template>
