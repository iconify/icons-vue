<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j940ol91w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j940ol91w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-check-big" /></template>
