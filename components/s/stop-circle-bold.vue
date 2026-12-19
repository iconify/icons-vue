<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x_youb1vr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x_youb1vr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:stop-circle-bold" /></template>
