<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z_r7mpb4g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z_r7mpb4g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-wide-down-s" /></template>
