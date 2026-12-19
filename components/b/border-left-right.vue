<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fh94udttd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fh94udttd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:border-left-right" /></template>
