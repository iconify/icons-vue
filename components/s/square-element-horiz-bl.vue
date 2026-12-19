<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o54zdk8ie.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o54zdk8ie"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-element-horiz-bl" /></template>
