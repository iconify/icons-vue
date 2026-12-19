<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mtg3-abgq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mtg3-abgq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:battery-medium" /></template>
