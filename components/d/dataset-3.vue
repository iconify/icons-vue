<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rh_729bgu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rh_729bgu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:dataset-3" /></template>
