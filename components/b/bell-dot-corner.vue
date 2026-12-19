<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ula39cb_m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ula39cb_m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:bell-dot-corner" /></template>
