<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c2hw_vz2n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c2hw_vz2n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:auto-scaling" /></template>
