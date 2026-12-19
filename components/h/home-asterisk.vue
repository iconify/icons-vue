<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v3a2vtxim.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v3a2vtxim"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:home-asterisk" /></template>
