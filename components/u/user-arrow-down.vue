<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vg3dspbve.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vg3dspbve"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:user-arrow-down" /></template>
