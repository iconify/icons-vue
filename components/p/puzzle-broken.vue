<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ipxvpptzn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path pathLength="100" class="ipxvpptzn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:puzzle-broken" /></template>
