<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xbr0l73ox.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xbr0l73ox"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:gamepad-directional-solid" /></template>
