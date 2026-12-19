<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wlvdu8-bv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wlvdu8-bv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:bluetooth-twotone" /></template>
