<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uy-sl32kp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uy-sl32kp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:search-2-information" /></template>
