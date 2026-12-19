<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fzp_kmbyv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fzp_kmbyv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:signal-off" /></template>
