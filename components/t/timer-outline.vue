<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hv7kfpb_o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hv7kfpb_o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:timer-outline" /></template>
