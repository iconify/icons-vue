<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/taao9vowc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="taao9vowc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hexagon-striped-2" /></template>
