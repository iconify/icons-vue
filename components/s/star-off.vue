<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv53um5lf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sv53um5lf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:star-off" /></template>
