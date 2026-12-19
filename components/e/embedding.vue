<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/swmkn4bxi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="swmkn4bxi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:embedding" /></template>
