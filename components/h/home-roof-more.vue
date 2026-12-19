<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/whp-bt3uk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="whp-bt3uk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:home-roof-more" /></template>
