<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xfhnzbbas.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xfhnzbbas"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:server-node-2" /></template>
