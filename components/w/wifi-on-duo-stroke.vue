<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kwgd_ybjn.css';
import '../../css/r/r2h1qfpsk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kwgd_ybjn"/><path class="r2h1qfpsk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:wifi-on-duo-stroke" /></template>
