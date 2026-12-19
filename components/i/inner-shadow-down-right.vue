<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sggfrzw-r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sggfrzw-r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:inner-shadow-down-right" /></template>
