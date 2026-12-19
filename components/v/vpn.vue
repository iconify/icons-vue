<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fm_udhp0n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fm_udhp0n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:vpn" /></template>
