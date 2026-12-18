<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lkfgyab7i.css';
import '../../css/w/wk2-h0bju.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lkfgyab7i"/><path class="wk2-h0bju"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:check-tick-square-duo-stroke" /></template>
