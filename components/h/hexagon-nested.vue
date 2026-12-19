<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wgsh0jbzy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wgsh0jbzy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hexagon-nested" /></template>
