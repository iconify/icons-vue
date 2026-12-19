<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mjndmu-_o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mjndmu-_o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-arrow-down-corner" /></template>
