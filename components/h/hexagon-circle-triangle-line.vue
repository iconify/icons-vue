<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vou9n_hhk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vou9n_hhk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hexagon-circle-triangle-line" /></template>
