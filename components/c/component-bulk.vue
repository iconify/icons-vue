<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/im-drpblh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="im-drpblh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:component-bulk" /></template>
