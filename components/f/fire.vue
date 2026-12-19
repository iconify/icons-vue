<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vp-vddb_i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vp-vddb_i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:fire" /></template>
