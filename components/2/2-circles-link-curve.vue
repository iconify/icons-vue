<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oris8_zmb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oris8_zmb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:2-circles-link-curve" /></template>
