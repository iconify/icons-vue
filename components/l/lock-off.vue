<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bm6qpbgpf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bm6qpbgpf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:lock-off" /></template>
