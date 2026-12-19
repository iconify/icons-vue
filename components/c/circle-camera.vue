<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/igv8lub7o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="igv8lub7o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-camera" /></template>
