<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k-w-00bls.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k-w-00bls"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:4-circles-connect-left-bottom" /></template>
