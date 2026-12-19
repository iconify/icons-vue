<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u_85glb2p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u_85glb2p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:stop-twotone" /></template>
