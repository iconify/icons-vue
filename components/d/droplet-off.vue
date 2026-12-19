<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/osqdddrpx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="osqdddrpx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:droplet-off" /></template>
