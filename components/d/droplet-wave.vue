<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tqw0_bewj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tqw0_bewj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:droplet-wave" /></template>
