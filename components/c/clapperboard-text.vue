<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n8r__2bxs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n8r__2bxs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:clapperboard-text" /></template>
