<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w_0_dsb6j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w_0_dsb6j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:flow-lines-arrow" /></template>
