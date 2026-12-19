<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s_bns830x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s_bns830x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:archive-arrow-left" /></template>
