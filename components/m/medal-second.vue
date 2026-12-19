<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uewa6ps_b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uewa6ps_b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:medal-second" /></template>
