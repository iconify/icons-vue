<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c19psvbcb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c19psvbcb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:brackets-dollar" /></template>
