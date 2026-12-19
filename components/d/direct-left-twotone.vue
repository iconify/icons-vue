<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m-y76tboa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m-y76tboa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:direct-left-twotone" /></template>
