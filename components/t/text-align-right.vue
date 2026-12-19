<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dqy1mf1uy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dqy1mf1uy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:text-align-right" /></template>
