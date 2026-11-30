<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/chy_46enq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="chy_46enq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:containerd-logo" /></template>
