<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vf-_xkb_y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vf-_xkb_y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:zensical" /></template>
