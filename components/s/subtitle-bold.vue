<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cnu-kdblc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cnu-kdblc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:subtitle-bold" /></template>
