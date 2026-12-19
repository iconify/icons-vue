<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/paak0xbro.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="paak0xbro"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:tunnel-road" /></template>
