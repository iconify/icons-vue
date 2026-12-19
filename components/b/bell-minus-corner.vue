<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gme9axqnn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gme9axqnn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:bell-minus-corner" /></template>
