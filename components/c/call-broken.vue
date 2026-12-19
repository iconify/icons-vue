<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yvlwiz_vf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yvlwiz_vf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:call-broken" /></template>
