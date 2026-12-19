<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jjm0p9kjq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jjm0p9kjq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:beaker" /></template>
