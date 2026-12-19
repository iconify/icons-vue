<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pb7ka2b8i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pb7ka2b8i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:cloud-node-2" /></template>
