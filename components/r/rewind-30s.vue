<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p4x561bvj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p4x561bvj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rewind-30s" /></template>
