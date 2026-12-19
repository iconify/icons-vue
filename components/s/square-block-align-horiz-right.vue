<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ova42kyfz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ova42kyfz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-block-align-horiz-right" /></template>
