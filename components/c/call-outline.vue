<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vypzcsbcl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vypzcsbcl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:call-outline" /></template>
